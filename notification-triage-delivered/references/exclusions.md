# Retailer-Carrier Exclusions for Delivered Email Triage

These combinations are excluded from all triage queries because they are known false positives, documented in RLOGs/CLOGs/ILOGs.

## Standard Exclusions (apply to all queries)

```sql
AND NOT (
  (retailer_moniker = 'michaelkors' AND carrier = 'cncp')
  OR (retailer_moniker = 'squareup' AND carrier = 'carrier')
  OR (retailer_moniker = 'fashionnova' AND carrier = 'hqtruck')
  OR (retailer_moniker = 'asics' AND carrier = 'givex')
  OR (retailer_moniker = 'qvc' AND carrier = 'rxo')
  OR (retailer_moniker = 'sephora' AND carrier IN ('doordash','uber'))
  OR (retailer_moniker = 'basspro' AND carrier IN ('electronic','inco'))
  OR (retailer_moniker = 'hibbett' AND carrier = 'hibb')                                  -- RLOG-1432
  OR (retailer_moniker = 'ralphlauren' AND (LOWER(checkout_locale) LIKE '%de' OR LOWER(tracking_number) LIKE '003%'))  -- RLOG-1144
  OR (retailer_moniker IN ('basspro','cabelas') AND (
        (carrier = 'fedex' AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%'))
        OR carrier IN ('electronic','inco','truck')
      ))
  OR (retailer_moniker = 'crewclothing' AND LOWER(order_number) LIKE 'jlp%')              -- RLOG-2098
  OR (retailer_moniker = 'qvc' AND carrier = 'other')
  OR (retailer_moniker IN ('michaelkors','michaelkors2') AND carrier = 'cncp')
  OR (retailer_moniker = 'petco' AND carrier = 'doordash' AND carrier_service = 'SameDayDelivery')  -- RLOG-1596
  OR (retailer_moniker = 'jwpepper' AND carrier = 'usps' AND LOWER(tracking_number) LIKE 'not_trackable_%')  -- RLOG-2117
  OR (retailer_moniker = 'basspro' AND carrier = 'fedex' AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%'))  -- RLOG-2142
  OR (retailer_moniker = 'hatchcollection' AND LOWER(order_number) NOT LIKE 'hc%')        -- RLOG-2277
  OR (retailer_moniker = 'westmarine' AND carrier IN ('custom carrier','custom'))
  OR (retailer_moniker = 'squareup' AND (carrier = 'ups-mi' OR (carrier = 'ups' AND tracking_number LIKE '80%')))
  OR (retailer_moniker = 'victoriassecret' AND LOWER(order_number) LIKE 'g%')
  OR carrier = 'pitneybowes'
  OR (retailer_moniker = 'manscaped' AND LOWER(order_number) NOT LIKE 'man%')
  OR (retailer_moniker = 'mymms' AND carrier = 'amazon')
  OR (retailer_moniker IN ('theshoecompany','dswca') AND carrier = 'purolator' AND LOWER(tracking_number) LIKE 'dummy%')
  OR (retailer_moniker = 'jdsports-emea' AND carrier IN ('auspost','ags01','shippit','postnl'))
  OR (retailer_moniker = 'vince' AND carrier = 'fedex' AND tracking_number LIKE '%-%')
)
```

## Tracking Event Exclusions

In addition to the above, exclude tracking numbers where terminal or recent events exist:

**Terminal events** (cancelled, returned, exceptions — should never get a delivered email):
```sql
event_code IN ('501','502','503','710','711')
```

**Recent in-transit events** (last 1 day — still moving, not settled):
```sql
event_code LIKE '3%' OR event_code LIKE '6%' OR event_code LIKE '7%' OR event_code LIKE '8%'
```

## Adding New Exclusions

When a new false-positive pattern is discovered via RLOG/CLOG, add the exclusion here and to the queries in `queries.md` Section 1. Document the ticket reference as a comment.
