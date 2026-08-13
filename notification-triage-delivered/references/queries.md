# Delivered Email Notification Triage — Queries

All queries are adapted for the BigQuery MCP tool (read-only SELECT, no DECLARE, no JS UDFs).

Replace placeholders before running:
- `{FROM_DATE}` → e.g. `DATE_SUB(CURRENT_DATE(), INTERVAL 19 DAY)`
- `{TO_DATE}` → e.g. `DATE_SUB(CURRENT_DATE(), INTERVAL 15 DAY)`
- `{RETAILER}` → e.g. `'nike'`
- `{CARRIER}` → e.g. `'fedex'`
- `{LOCALE}` → e.g. `'en_us'`
- `{MIN_ORDERS}` → default `500`
- `{DROP_THRESHOLD}` → default `0` (show all), or `10` to filter high-drop retailers

**Default date range:**
- Orders: `DATE_SUB(CURRENT_DATE(), INTERVAL 19 DAY)` to `DATE_SUB(CURRENT_DATE(), INTERVAL 15 DAY)`
- Supporting tables buffer: same FROM_DATE (add `INTERVAL 1 DAY` earlier if needed)

**Important:** The JS UDF `parse_options` (which filters by locale notification preferences) cannot run in the MCP tool. These queries simplify that step. For precise locale-level notification enablement filtering, use Noflake directly.

---

## Section 1: Retailer-Level Broad Scan

Shows all retailers sorted by volume and drop %. Start here for every investigation.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE DATE(order_date) >= {FROM_DATE}
    AND DATE(order_date) <= {TO_DATE}
    AND NOT (
      (retailer_moniker = 'michaelkors' AND carrier = 'cncp')
      OR (retailer_moniker = 'squareup' AND carrier = 'carrier')
      OR (retailer_moniker = 'fashionnova' AND carrier = 'hqtruck')
      OR (retailer_moniker = 'asics' AND carrier = 'givex')
      OR (retailer_moniker = 'qvc' AND carrier = 'rxo')
      OR (retailer_moniker = 'sephora' AND carrier IN ('doordash','uber'))
      OR (retailer_moniker = 'basspro' AND carrier IN ('electronic','inco'))
      OR (retailer_moniker = 'hibbett' AND carrier = 'hibb')
      OR (retailer_moniker = 'ralphlauren' AND (LOWER(checkout_locale) LIKE '%de' OR LOWER(tracking_number) LIKE '003%'))
      OR (retailer_moniker IN ('basspro','cabelas') AND (
            (carrier = 'fedex' AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%'))
            OR carrier IN ('electronic','inco','truck')
          ))
      OR (retailer_moniker = 'crewclothing' AND LOWER(order_number) LIKE 'jlp%')
      OR (retailer_moniker = 'qvc' AND carrier = 'other')
      OR (retailer_moniker IN ('michaelkors','michaelkors2') AND carrier = 'cncp')
      OR (retailer_moniker = 'petco' AND carrier = 'doordash' AND carrier_service = 'SameDayDelivery')
      OR (retailer_moniker = 'jwpepper' AND carrier = 'usps' AND LOWER(tracking_number) LIKE 'not_trackable_%')
      OR (retailer_moniker = 'basspro' AND carrier = 'fedex' AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%'))
      OR (retailer_moniker = 'hatchcollection' AND LOWER(order_number) NOT LIKE 'hc%')
      OR (retailer_moniker = 'westmarine' AND carrier IN ('custom carrier','custom'))
    )
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
    -- To scope to one retailer, uncomment:
    -- AND retailer_moniker = '{RETAILER}'
),

-- Exclude tracking numbers with terminal/return events
terminal_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code IN ('501','502','503','710','711')
),

-- Exclude tracking numbers with recent in-transit events (last 1 day)
in_transit_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND (event_code LIKE '3%' OR event_code LIKE '6%' OR event_code LIKE '7%' OR event_code LIKE '8%')
),

not_supposed_to_send AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier_moniker,
    LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND (
      (request_failure_reason IN (
        'Trigger rule evaluated to true with action do not send notification',
        'Trigger failed due to invalid trigger channel carrier combination'
       ) AND notification_event_type = 'delivered_standard')
      OR user_action = '[{"action":"dont_send_notification"}]'
    )
),

template_missing AS (
  SELECT DISTINCT retailer_moniker, LOWER(checkout_locale) AS locale
  FROM analytics.v_notification_service
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'delivered_standard'
),

tracking AS (
  SELECT
    retailer_moniker,
    carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code = '500'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT
    LOWER(tracking_number) AS tracking_no,
    MIN(type) AS type
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type IN ('injection','delivery')
    AND notification_type = 'delivered_standard'
  GROUP BY 1
),

joined AS (
  SELECT DISTINCT
    o.retailer_moniker,
    o.tracking_no,
    t.event_code,
    t.time_lag,
    s.type
  FROM orders o
  LEFT JOIN terminal_events te ON o.tracking_no = te.tracking_no
  LEFT JOIN in_transit_events ie ON o.tracking_no = ie.tracking_no
  LEFT JOIN not_supposed_to_send ns
    ON o.retailer_moniker = ns.retailer_moniker
    AND o.carrier_moniker = ns.carrier_moniker
    AND o.tracking_no = ns.tracking_no
  LEFT JOIN template_missing tm
    ON o.retailer_moniker = tm.retailer_moniker
    AND o.locale = tm.locale
  LEFT JOIN tracking t
    ON o.retailer_moniker = t.retailer_moniker
    AND o.carrier_moniker = t.carrier_moniker
    AND o.tracking_no = t.tracking_no
  LEFT JOIN sparkpost s ON o.tracking_no = s.tracking_no
  WHERE te.tracking_no IS NULL        -- exclude terminal events
    AND ie.tracking_no IS NULL        -- exclude in-transit
    AND ns.tracking_no IS NULL        -- exclude suppressed
    AND tm.retailer_moniker IS NULL   -- exclude template-missing locales
)

SELECT
  retailer_moniker AS Retailer,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '500', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(type = 'injection' AND (SELECT type FROM sparkpost WHERE tracking_no = j.tracking_no) = 'injection', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(event_code = '500' AND time_lag < 24 AND (type IS NULL OR type = ''), tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS pipeline_drop_pct
FROM joined j
GROUP BY 1
HAVING COUNT(DISTINCT tracking_no) > {MIN_ORDERS}
ORDER BY total_shipments DESC, overall_drop_pct DESC
LIMIT 100
```

> **Simpler Sparkpost drop calculation** — the correlated subquery above can be slow. Alternative: use two separate sparkpost CTEs (injection / delivery) like in Section 2.

---

## Section 2: Retailer × Carrier Drill-Down

Use when a specific retailer has high drop and you want to see which carrier(s) are responsible.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE DATE(order_date) >= {FROM_DATE}
    AND DATE(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Add standard exclusions from Section 1 here if needed
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
    -- Optional: AND carrier = '{CARRIER}'
),

terminal_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code IN ('501','502','503','710','711')
    AND retailer_moniker = '{RETAILER}'
),

in_transit_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND (event_code LIKE '3%' OR event_code LIKE '6%' OR event_code LIKE '7%' OR event_code LIKE '8%')
    AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
         AND notification_event_type = 'delivered_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

template_missing AS (
  SELECT DISTINCT retailer_moniker, LOWER(checkout_locale) AS locale
  FROM analytics.v_notification_service
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'delivered_standard'
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT
    retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code = '500'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost_injection AS (
  SELECT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type = 'injection'
    AND notification_type = 'delivered_standard'
),

sparkpost_delivery AS (
  SELECT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type = 'delivery'
    AND notification_type = 'delivered_standard'
),

joined AS (
  SELECT DISTINCT
    o.retailer_moniker,
    o.carrier_moniker,
    o.tracking_no,
    t.event_code,
    t.time_lag,
    si.tracking_no AS injected,
    sd.tracking_no AS delivered
  FROM orders o
  LEFT JOIN terminal_events te ON o.tracking_no = te.tracking_no
  LEFT JOIN in_transit_events ie ON o.tracking_no = ie.tracking_no
  LEFT JOIN not_supposed_to_send ns
    ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
  LEFT JOIN template_missing tm
    ON o.retailer_moniker = tm.retailer_moniker AND o.locale = tm.locale
  LEFT JOIN tracking t
    ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
  LEFT JOIN sparkpost_injection si ON o.tracking_no = si.tracking_no
  LEFT JOIN sparkpost_delivery sd ON o.tracking_no = sd.tracking_no
  WHERE te.tracking_no IS NULL
    AND ie.tracking_no IS NULL
    AND ns.tracking_no IS NULL
    AND tm.retailer_moniker IS NULL
)

SELECT
  retailer_moniker AS Retailer,
  carrier_moniker AS Carrier,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(delivered IS NOT NULL, tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(delivered IS NOT NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '500', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(injected IS NOT NULL AND delivered IS NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(event_code = '500' AND time_lag < 24 AND injected IS NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS pipeline_drop_pct
FROM joined
GROUP BY 1, 2
HAVING COUNT(DISTINCT tracking_no) > 10
ORDER BY total_shipments DESC, overall_drop_pct DESC
```

---

## Section 3: Retailer × Locale Drill-Down

Use when you suspect a locale-specific issue — missing template, new locale, international drop.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE DATE(order_date) >= {FROM_DATE}
    AND DATE(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Add standard exclusions from Section 1 if needed
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
),

terminal_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code IN ('501','502','503','710','711')
    AND retailer_moniker = '{RETAILER}'
),

in_transit_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND (event_code LIKE '3%' OR event_code LIKE '6%' OR event_code LIKE '7%' OR event_code LIKE '8%')
    AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
         AND notification_event_type = 'delivered_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

-- Note: for locale drill-down, we do NOT exclude template_missing locales
-- so we can SEE which locales have template issues
template_missing AS (
  SELECT DISTINCT retailer_moniker, LOWER(checkout_locale) AS locale
  FROM analytics.v_notification_service
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'delivered_standard'
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code = '500'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost_injection AS (
  SELECT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type = 'injection'
    AND notification_type = 'delivered_standard'
),

sparkpost_delivery AS (
  SELECT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type = 'delivery'
    AND notification_type = 'delivered_standard'
),

joined AS (
  SELECT DISTINCT
    o.retailer_moniker,
    o.locale,
    o.tracking_no,
    t.event_code,
    t.time_lag,
    si.tracking_no AS injected,
    sd.tracking_no AS delivered,
    IF(tm.locale IS NOT NULL, TRUE, FALSE) AS template_missing
  FROM orders o
  LEFT JOIN terminal_events te ON o.tracking_no = te.tracking_no
  LEFT JOIN in_transit_events ie ON o.tracking_no = ie.tracking_no
  LEFT JOIN not_supposed_to_send ns
    ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
  LEFT JOIN template_missing tm ON o.retailer_moniker = tm.retailer_moniker AND o.locale = tm.locale
  LEFT JOIN tracking t
    ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
  LEFT JOIN sparkpost_injection si ON o.tracking_no = si.tracking_no
  LEFT JOIN sparkpost_delivery sd ON o.tracking_no = sd.tracking_no
  WHERE te.tracking_no IS NULL
    AND ie.tracking_no IS NULL
    AND ns.tracking_no IS NULL
)

SELECT
  retailer_moniker AS Retailer,
  locale,
  ANY_VALUE(template_missing) AS has_template_missing,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(delivered IS NOT NULL, tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(delivered IS NOT NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '500', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(injected IS NOT NULL AND delivered IS NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(event_code = '500' AND time_lag < 24 AND injected IS NULL, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS pipeline_drop_pct
FROM joined
GROUP BY 1, 2
HAVING COUNT(DISTINCT tracking_no) > 5
ORDER BY total_shipments DESC, overall_drop_pct DESC
```

> If `has_template_missing = TRUE` and `overall_drop_pct` is very high, the template is missing for that locale. Action: create the email template in the retailer's config.

---

## Section 4: Per-Tracking-Number Debug

Classifies each undelivered tracking number into a root cause. Use for deep investigation or sharing examples.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(order_number) AS order_no,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE DATE(order_date) >= {FROM_DATE}
    AND DATE(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Add standard exclusions from Section 1 if needed
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
    -- Optional: AND carrier = '{CARRIER}'
    -- Optional: AND LOWER(checkout_locale) = '{LOCALE}'
),

terminal_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code IN ('501','502','503','710','711')
    AND retailer_moniker = '{RETAILER}'
),

in_transit_events AS (
  SELECT DISTINCT LOWER(tracking_number) AS tracking_no
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND (event_code LIKE '3%' OR event_code LIKE '6%' OR event_code LIKE '7%' OR event_code LIKE '8%')
    AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
         AND notification_event_type = 'delivered_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

template_missing AS (
  SELECT DISTINCT retailer_moniker, LOWER(checkout_locale) AS locale
  FROM analytics.v_notification_service
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'delivered_standard'
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE DATE(event_ts) >= {FROM_DATE}
    AND event_code = '500'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT
    LOWER(tracking_number) AS tracking_no,
    MAX(IF(type = 'injection', LOWER(tracking_number), NULL)) AS sparkpost_injection,
    MAX(IF(type = 'delivery', LOWER(tracking_number), NULL)) AS sparkpost_delivery
  FROM analytics.v_sparkpost
  WHERE DATE(`timestamp`) >= {FROM_DATE}
    AND type IN ('injection','delivery')
    AND notification_type = 'delivered_standard'
  GROUP BY 1
)

SELECT DISTINCT
  o.retailer_moniker,
  o.carrier_moniker,
  o.tracking_no,
  o.locale,
  o.order_no,
  CASE
    WHEN t.event_code IS NULL          THEN 'Missing Scan'
    WHEN t.time_lag >= 24              THEN 'Carrier Delay'
    WHEN s.sparkpost_injection IS NOT NULL THEN 'Sparkpost Drop'
    ELSE                                    'Messaging Pipeline Drop'
  END AS drop_due_to
FROM orders o
LEFT JOIN terminal_events te ON o.tracking_no = te.tracking_no
LEFT JOIN in_transit_events ie ON o.tracking_no = ie.tracking_no
LEFT JOIN tracking t
  ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
LEFT JOIN template_missing tm ON o.retailer_moniker = tm.retailer_moniker AND o.locale = tm.locale
LEFT JOIN not_supposed_to_send ns
  ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
LEFT JOIN sparkpost s ON o.tracking_no = s.tracking_no
WHERE te.tracking_no IS NULL
  AND ie.tracking_no IS NULL
  AND tm.retailer_moniker IS NULL
  AND ns.tracking_no IS NULL
  AND s.sparkpost_delivery IS NULL    -- only show undelivered
-- Optional: AND drop_due_to = '{drop_due_to}'  e.g. 'Missing Scan'
ORDER BY 1, 2, 3
LIMIT 1000
```

### Summary by Root Cause (wrap the above):

```sql
SELECT
  retailer_moniker,
  carrier_moniker,
  drop_due_to,
  COUNT(*) AS count
FROM ( /* paste Section 4 query above, removing final LIMIT */ ) sub
GROUP BY 1, 2, 3
ORDER BY count DESC
```

---

## Section 5: Atlas Tracking Event Lookup

Inspect raw events for a specific tracking number — useful for verifying scan 500 presence, latency, source.

```sql
SELECT
  retailer_moniker,
  carrier_moniker,
  tracking_number,
  order_number,
  event_code,
  event_code_description,
  event_ts,
  event_created_ts,
  ROUND(CAST(event_created_ts_epoch - event_ts_epoch AS FLOAT64) / 3600000.0) AS latency_hours,
  CASE
    WHEN event_source = 'API' AND message_origin = 'CarrierDataIngestionAPI' THEN 'WEBHOOK'
    ELSE event_source
  END AS source,
  event_desc,
  current_status,
  current_event_code,
  CONCAT(
    'https://tracking.narvar.com/tracking/', retailer_moniker, '/', carrier_moniker,
    '?tracking_numbers=', tracking_number,
    COALESCE(CONCAT('&order_number=', order_number), '')
  ) AS narvar_tracking_url
FROM analytics.v_atlas_tracking_event
WHERE event_ts >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND retailer_moniker = '{RETAILER}'
  AND tracking_number = '{TRACKING_NUMBER}'
  AND carrier_moniker IS NOT NULL AND carrier_moniker != ''
ORDER BY event_ts ASC
LIMIT 100
```

---

## Section 6: Template Missing Check

Quick audit of 404 errors (missing email templates) by locale for a retailer.

```sql
SELECT
  retailer_moniker,
  checkout_locale,
  notification_event_type,
  notification_channel,
  COUNT(*) AS error_count
FROM analytics.v_notification_service
WHERE DATE(event_ts) >= {FROM_DATE}
  AND request_failure_code = '404'
  AND notification_channel = 'email'
  AND notification_event_type = 'delivered_standard'
  AND retailer_moniker = '{RETAILER}'
GROUP BY 1, 2, 3, 4
ORDER BY error_count DESC
```

---

## Section 7: Sparkpost Injection vs Delivery Check

Quick check to find tracking numbers that were injected but never delivered (Sparkpost drop).

```sql
SELECT
  LOWER(tracking_number) AS tracking_no,
  MAX(IF(type = 'injection', 1, 0)) AS was_injected,
  MAX(IF(type = 'delivery', 1, 0)) AS was_delivered,
  MIN(`timestamp`) AS first_event_ts
FROM analytics.v_sparkpost
WHERE DATE(`timestamp`) >= {FROM_DATE}
  AND type IN ('injection','delivery')
  AND notification_type = 'delivered_standard'
  -- Optional: AND retailer_moniker = '{RETAILER}'
GROUP BY 1
HAVING was_injected = 1 AND was_delivered = 0
ORDER BY first_event_ts DESC
LIMIT 500
```
