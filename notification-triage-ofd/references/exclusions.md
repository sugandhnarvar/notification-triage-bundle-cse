# Excluded Retailer-Carrier Combinations

These are known false positives excluded from the notification triage. Each has an associated RLOG/CLOG/ILOG ticket.

## Hardcoded Exclusions (in all queries)

```sql
AND NOT (
    (retailer_moniker = 'michaelkors' AND carrier = 'cncp')                                    -- RLOG-895
    OR (retailer_moniker = 'squareup' AND carrier = 'carrier')                                  -- RLOG-988
    OR (retailer_moniker = 'fashionnova' AND carrier = 'hqtruck')                               -- RLOG-979
    OR (retailer_moniker = 'asics' AND carrier = 'givex')                                       -- RLOG-984
    OR (retailer_moniker = 'qvc' AND carrier = 'rxo')                                           -- RLOG-1433
    OR (retailer_moniker = 'sephora' AND carrier IN ('doordash','uber'))                        -- RLOG-1589
    OR (retailer_moniker = 'basspro' AND carrier IN ('electronic','inco'))                      -- RLOG-1725
)
```

## Extended Exclusions (from excluded_orders snippet)

```sql
    OR (retailer_moniker = 'hibbett' AND carrier = 'hibb')                                     -- RLOG-1432
    OR (retailer_moniker = 'petco' AND carrier = 'doordash'
        AND carrier_service = 'SameDayDelivery')                                                -- RLOG-1596
    OR (retailer_moniker = 'jwpepper' AND carrier = 'usps'
        AND LOWER(tracking_number) LIKE 'not_trackable_%')                                      -- RLOG-2117
    OR (retailer_moniker = 'ralphlauren'
        AND (LOWER(checkout_locale) LIKE '%de'
             OR LOWER(tracking_number) LIKE '003%'))                                            -- RLOG-1144
    OR (retailer_moniker IN ('basspro','cabelas')
        AND ((carrier = 'fedex'
              AND (LOWER(tracking_number) LIKE 'w%' OR LOWER(tracking_number) LIKE 'y%'))
             OR carrier IN ('electronic','inco','truck')))                                      -- RLOG-2142, CLOG-6357
    OR (retailer_moniker = 'crewclothing'
        AND LOWER(order_number) LIKE 'jlp%')                                                   -- RLOG-2098
    OR (retailer_moniker = 'hatchcollection'
        AND LOWER(order_number) NOT LIKE 'hc%')                                                -- RLOG-2277
    OR (retailer_moniker IN ('westmarinepro','westmarine')
        AND carrier IN ('custom carrier','custom','van','generic no carrier','no carrier',
                        'wbvn','scvn','sdvn','ocvn','lbvn','mdvn','smve','spve','osve',
                        'jkve','vtvn','peve','ssvn','vave','klve','sjvn','ipve','bkve',
                        'mive','wove','pove','flve','mcve','chve','not found in list',
                        'fmve','hyve','abve','ebvn','neve','esve','sbvn','npve','ward',
                        'mtve','pro van','onerail','seve','cgve','walmartgolocal'))             -- RLOG-2101, CLOG-6614
    OR (retailer_moniker = 'crewclothing' AND carrier = 'royalmail-is'
        AND LOWER(tracking_number) LIKE 'st%')                                                  -- RLOG-2597
    OR (retailer_moniker = 'qvc' AND carrier = 'other')                                        -- RLOG-2765
    OR (retailer_moniker IN ('michaelkors','michaelkors2') AND carrier = 'cncp')               -- RLOG-988, 3766
    OR (retailer_moniker = 'squareup'
        AND (carrier = 'ups-mi'
             OR (carrier = 'ups' AND tracking_number LIKE '80%')))                              -- ILOG-4452
    OR (retailer_moniker = 'victoriassecret'
        AND LOWER(order_number) LIKE 'g%')                                                      -- RLOG-2890
    OR (retailer_moniker = 'loopearplugs' AND carrier = 'other')                               -- CLOG-6434
    OR (retailer_moniker = 'peoplesjewellers'
        AND fulfillment_status = 'PICKED_UP')                                                   -- CLOG-6590
    OR carrier = 'pitneybowes'
    OR (retailer_moniker = 'manscaped'
        AND LOWER(order_number) NOT LIKE 'man%')
    OR (retailer_moniker = 'mymms' AND carrier = 'amazon')                                     -- CLOG-6744
    OR (retailer_moniker IN ('theshoecompany','dswca')
        AND carrier = 'purolator'
        AND LOWER(tracking_number) LIKE 'dummy%')
    OR (retailer_moniker = 'jdsports-emea'
        AND carrier IN ('auspost','ags01','shippit','postnl'))                                  -- ILOG-3275, 3276, CLOG-6367
    OR (retailer_moniker = 'vince' AND carrier = 'fedex'
        AND tracking_number LIKE '%-%')                                                         -- RLOG-4551
```

## Notes
- Some exclusions reference `carrier_service` or `fulfillment_status` fields that may not be available in all tables. When querying `v_order_details_flattened`, check if the field exists; if not, skip that exclusion.
- The `order_number` based exclusions (crewclothing, hatchcollection, victoriassecret, manscaped) require the order_number field.
- `carrier = 'pitneybowes'` is a blanket exclusion across all retailers.
