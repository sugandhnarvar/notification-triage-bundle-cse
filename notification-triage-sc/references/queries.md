# Notification Triage Queries

All queries are adapted for the BigQuery MCP tool (read-only SELECT, no DECLARE, no JS UDFs).

Replace `{FROM_DATE}`, `{TO_DATE}`, `{RETAILER}`, `{CARRIER}`, `{MIN_ORDERS}`, `{DROP_THRESHOLD}` with actual values.

**Default date range:**
- `{FROM_DATE}` = `DATE_SUB(CURRENT_DATE(), INTERVAL 11 DAY)`
- `{TO_DATE}` = `DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)`
- Buffer for supporting tables: `DATE_SUB(CURRENT_DATE(), INTERVAL 12 DAY)`
- `{MIN_ORDERS}` = 500 (default)
- `{DROP_THRESHOLD}` = 0 (show all, or set higher like 10 to filter)

**Important:** Because the JS UDF `parse_options` can't run in the MCP tool, the locale-level notification preference filtering is omitted from these queries. This means results may include orders for locales where the retailer hasn't enabled notifications. For precise locale filtering, run the original query in Noflake.

---

## Section 1: Broad Retailer-Level Scan

Quick overview of all retailers with notification drops. Uses the simplified approach (no locale/preference filtering).

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE date(order_date) >= {FROM_DATE}
    AND date(order_date) <= {TO_DATE}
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
      OR (retailer_moniker IN ('basspro','cabelas') AND ((carrier = 'fedex' AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%')) OR carrier IN ('electronic','inco','truck')))
      OR (retailer_moniker = 'crewclothing' AND LOWER(order_number) LIKE 'jlp%')
      OR (retailer_moniker = 'qvc' AND carrier = 'other')
      OR (retailer_moniker IN ('michaelkors','michaelkors2') AND carrier = 'cncp')
      OR (retailer_moniker = 'squareup' AND (carrier = 'ups-mi' OR (carrier = 'ups' AND tracking_number LIKE '80%')))
      OR (retailer_moniker = 'victoriassecret' AND LOWER(order_number) LIKE 'g%')
      OR carrier = 'pitneybowes'
      OR (retailer_moniker = 'manscaped' AND LOWER(order_number) NOT LIKE 'man%')
      OR (retailer_moniker = 'mymms' AND carrier = 'amazon')
      OR (retailer_moniker IN ('theshoecompany','dswca') AND carrier = 'purolator' AND LOWER(tracking_number) LIKE 'dummy%')
      OR (retailer_moniker = 'jdsports-emea' AND carrier IN ('auspost','ags01','shippit','postnl'))
      OR (retailer_moniker = 'vince' AND carrier = 'fedex' AND tracking_number LIKE '%-%')
    )
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
    -- Optional: filter to specific retailer
    -- AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier_moniker,
    LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
          AND notification_event_type = 'shipment_confirmation_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
),

tracking AS (
  SELECT
    retailer_moniker,
    carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND event_code = '300'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT
    LOWER(tracking_number) AS tracking_no,
    MIN(type) AS type
  FROM analytics.v_sparkpost
  WHERE date(timestamp) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND type IN ('injection','delivery')
    AND notification_type = 'shipment_confirmation_standard'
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
  LEFT JOIN tracking t
    ON o.retailer_moniker = t.retailer_moniker
    AND o.carrier_moniker = t.carrier_moniker
    AND o.tracking_no = t.tracking_no
  LEFT JOIN not_supposed_to_send ns
    ON o.retailer_moniker = ns.retailer_moniker
    AND o.carrier_moniker = ns.carrier_moniker
    AND o.tracking_no = ns.tracking_no
  LEFT JOIN sparkpost s
    ON o.tracking_no = s.tracking_no
  WHERE ns.tracking_no IS NULL
)

SELECT
  retailer_moniker AS Retailer,
  CASE
    WHEN retailer_moniker IN ({STRAT_LIST}) THEN 'STRAT'
    WHEN retailer_moniker IN ({ENT_LIST}) THEN 'ENT'
    WHEN retailer_moniker IN ({MM_LIST}) THEN 'MM'
    ELSE 'OTHER'
  END AS market_category,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '300', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(type = 'injection', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(event_code = '300' AND time_lag < 24 AND (type IS NULL OR type = ''), tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS pipeline_drop_pct
FROM joined
GROUP BY 1, 2
HAVING COUNT(DISTINCT tracking_no) > {MIN_ORDERS}
ORDER BY total_shipments DESC, overall_drop_pct DESC
LIMIT 50
```

**Note on account lists:** The STRAT/ENT/MM IN clauses are very long. When running in BigQuery MCP, you may need to either:
- Filter to a specific segment by adding `AND retailer_moniker IN (...)` in the orders CTE
- Or omit the market_category CASE and just show all retailers
- The full lists are in `references/account_lists.md`

---

## Section 2: Retailer × Locale Drill-Down

Use when you suspect a locale-specific issue (missing template, locale not enabled).

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE date(order_date) >= {FROM_DATE}
    AND date(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Include all standard exclusions here (see Section 1)
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
),

template_missing AS (
  SELECT DISTINCT retailer_moniker, checkout_locale
  FROM analytics.v_notification_service
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'shipment_confirmation_standard'
    AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
          AND notification_event_type = 'shipment_confirmation_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND event_code = '300'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT LOWER(tracking_number) AS tracking_no, MIN(type) AS type
  FROM analytics.v_sparkpost
  WHERE date(timestamp) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND type IN ('injection','delivery')
    AND notification_type = 'shipment_confirmation_standard'
  GROUP BY 1
),

joined AS (
  SELECT DISTINCT
    o.retailer_moniker, o.locale, o.tracking_no,
    t.event_code, t.time_lag, s.type
  FROM orders o
  LEFT JOIN tracking t ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
  LEFT JOIN template_missing tm ON o.retailer_moniker = tm.retailer_moniker AND o.locale = tm.checkout_locale
  LEFT JOIN not_supposed_to_send ns ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
  LEFT JOIN sparkpost s ON o.tracking_no = s.tracking_no
  WHERE tm.retailer_moniker IS NULL  -- exclude template-missing locales
    AND ns.tracking_no IS NULL        -- exclude suppressed notifications
)

SELECT
  retailer_moniker AS Retailer,
  locale,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '300', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(type = 'injection', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct
FROM joined
GROUP BY 1, 2
HAVING COUNT(DISTINCT tracking_no) > 10
ORDER BY total_shipments DESC, overall_drop_pct DESC
```

---

## Section 3: Retailer × Carrier Drill-Down

Use when you suspect a carrier-specific issue.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE date(order_date) >= {FROM_DATE}
    AND date(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Include all standard exclusions here (see Section 1)
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
          AND notification_event_type = 'shipment_confirmation_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND event_code = '300'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT LOWER(tracking_number) AS tracking_no, MIN(type) AS type
  FROM analytics.v_sparkpost
  WHERE date(timestamp) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND type IN ('injection','delivery')
    AND notification_type = 'shipment_confirmation_standard'
  GROUP BY 1
),

joined AS (
  SELECT DISTINCT
    o.retailer_moniker, o.carrier_moniker, o.tracking_no,
    t.event_code, t.time_lag, s.type
  FROM orders o
  LEFT JOIN tracking t ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
  LEFT JOIN not_supposed_to_send ns ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
  LEFT JOIN sparkpost s ON o.tracking_no = s.tracking_no
  WHERE ns.tracking_no IS NULL
)

SELECT
  retailer_moniker AS Retailer,
  carrier_moniker AS Carrier,
  COUNT(DISTINCT tracking_no) AS total_shipments,
  COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) AS total_emails,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(type = 'delivery', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS overall_drop_pct,
  ROUND(100 - 100.0 * COUNT(DISTINCT IF(event_code = '300', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS carrier_drop_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(time_lag >= 24, tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS delayed_scans_pct,
  ROUND(100.0 * COUNT(DISTINCT IF(type = 'injection', tracking_no, NULL)) / COUNT(DISTINCT tracking_no), 2) AS sparkpost_drop_pct
FROM joined
GROUP BY 1, 2
HAVING COUNT(DISTINCT tracking_no) > 10
ORDER BY total_shipments DESC, overall_drop_pct DESC
```

---

## Section 4: Per-Tracking-Number Root Cause Debug

Classifies each undelivered tracking number into a root cause bucket.

```sql
WITH orders AS (
  SELECT DISTINCT
    retailer_moniker,
    carrier AS carrier_moniker,
    LOWER(order_number) AS order_no,
    LOWER(tracking_number) AS tracking_no,
    LOWER(checkout_locale) AS locale
  FROM analytics.v_order_details_flattened
  WHERE date(order_date) >= {FROM_DATE}
    AND date(order_date) <= {TO_DATE}
    AND retailer_moniker = '{RETAILER}'
    -- Include all standard exclusions here
    AND carrier IS NOT NULL AND carrier != ''
    AND tracking_number IS NOT NULL AND tracking_number != ''
    AND ship_date IS NOT NULL AND ship_date != ''
    AND checkout_locale IS NOT NULL AND checkout_locale != ''
    -- Optional carrier filter:
    -- AND carrier = '{CARRIER}'
),

template_missing AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, notification_event_type, checkout_locale
  FROM analytics.v_notification_service
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND request_failure_code = '404'
    AND notification_channel = 'email'
    AND notification_event_type = 'shipment_confirmation_standard'
    AND retailer_moniker = '{RETAILER}'
),

not_supposed_to_send AS (
  SELECT DISTINCT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no
  FROM analytics.v_rules_engine_pulsar_debug
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND ((request_failure_reason IN (
            'Trigger rule evaluated to true with action do not send notification',
            'Trigger failed due to invalid trigger channel carrier combination')
          AND notification_event_type = 'shipment_confirmation_standard')
         OR user_action = '[{"action":"dont_send_notification"}]')
    AND retailer_moniker = '{RETAILER}'
),

tracking AS (
  SELECT retailer_moniker, carrier_moniker, LOWER(tracking_number) AS tracking_no, event_code,
    MIN(TIMESTAMP_DIFF(event_created_ts, event_ts, HOUR)) AS time_lag
  FROM analytics.v_atlas_tracking_event
  WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND event_code = '300'
    AND retailer_moniker = '{RETAILER}'
  GROUP BY 1,2,3,4
),

sparkpost AS (
  SELECT
    LOWER(tracking_number) AS tracking_no,
    MAX(IF(type = 'injection', LOWER(tracking_number), NULL)) AS sparkpost_injection,
    MAX(IF(type = 'delivery', LOWER(tracking_number), NULL)) AS sparkpost_delivery
  FROM analytics.v_sparkpost
  WHERE date(timestamp) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
    AND type IN ('injection','delivery')
    AND notification_type = 'shipment_confirmation_standard'
  GROUP BY 1
)

SELECT DISTINCT
  o.retailer_moniker,
  o.carrier_moniker,
  o.tracking_no,
  o.locale,
  o.order_no,
  CASE
    WHEN t.event_code IS NULL THEN 'Missing Scan'
    WHEN t.time_lag > 24 THEN 'Carrier Delay'
    WHEN s.sparkpost_injection IS NOT NULL THEN 'Sparkpost Drop'
    ELSE 'Messaging Pipeline Drop'
  END AS drop_due_to
FROM orders o
LEFT JOIN tracking t ON o.retailer_moniker = t.retailer_moniker AND o.carrier_moniker = t.carrier_moniker AND o.tracking_no = t.tracking_no
LEFT JOIN template_missing tm ON o.retailer_moniker = tm.retailer_moniker AND o.locale = tm.checkout_locale
LEFT JOIN not_supposed_to_send ns ON o.retailer_moniker = ns.retailer_moniker AND o.carrier_moniker = ns.carrier_moniker AND o.tracking_no = ns.tracking_no
LEFT JOIN sparkpost s ON o.tracking_no = s.tracking_no
WHERE tm.retailer_moniker IS NULL
  AND ns.tracking_no IS NULL
  AND s.sparkpost_delivery IS NULL  -- only show undelivered
ORDER BY 1,2,3
LIMIT 1000
```

### To get a summary by root cause:
Wrap the above as a subquery and aggregate:

```sql
SELECT
  retailer_moniker,
  carrier_moniker,
  drop_due_to,
  COUNT(*) AS count
FROM ( ... above query ... ) sub
GROUP BY 1, 2, 3
ORDER BY count DESC
```

---

## Section 5: Atlas Tracking Event Lookup

For checking specific tracking numbers — whether events were received, source, latency.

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
  CONCAT('https://tracking.narvar.com/tracking/', retailer_moniker, '/', carrier_moniker,
         '?tracking_numbers=', tracking_number,
         COALESCE(CONCAT('&order_number=', order_number), '')) AS narvar_tracking_url
FROM analytics.v_atlas_tracking_event
WHERE event_ts >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND event_ts < TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND retailer_moniker = '{RETAILER}'
  AND tracking_number = '{TRACKING_NUMBER}'
  AND carrier_moniker IS NOT NULL AND carrier_moniker != ''
  AND event_source IS NOT NULL AND event_source != ''
ORDER BY event_ts
LIMIT 100
```

---

## Section 6: Quick Overview (Pre-Aggregated)

Uses `v_agg_daily_messaging_funnel` for a fast high-level check without heavy joins.

```sql
SELECT
  retailer,
  order_date,
  total_shipments,
  total_shipment_confirmation_injected AS sc_injected,
  total_shipment_confirmation_delivered AS sc_delivered,
  total_300_shipments AS scan_300,
  total_shipments - total_300_shipments AS missing_scan_300,
  total_shipment_confirmation_injected - total_shipment_confirmation_delivered AS sparkpost_gap
FROM analytics.v_agg_daily_messaging_funnel
WHERE order_date >= {FROM_DATE}
  AND order_date <= {TO_DATE}
  AND total_shipments > 100
  -- Optional retailer filter:
  -- AND retailer = '{RETAILER}'
ORDER BY total_shipments DESC
LIMIT 50
```

---

## Section 7: Template Missing Check

Quick check for 404 errors (missing templates) for a retailer.

```sql
SELECT DISTINCT
  retailer_moniker,
  checkout_locale,
  notification_event_type,
  notification_channel,
  COUNT(*) AS error_count
FROM analytics.v_notification_service
WHERE date(event_ts) >= DATE_SUB({FROM_DATE}, INTERVAL 1 DAY)
  AND request_failure_code = '404'
  AND notification_channel = 'email'
  AND notification_event_type = 'shipment_confirmation_standard'
  AND retailer_moniker = '{RETAILER}'
GROUP BY 1,2,3,4
ORDER BY error_count DESC
```
