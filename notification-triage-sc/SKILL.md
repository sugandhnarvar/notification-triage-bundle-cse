---
name: notification-triage-sc
description: >
  Triage shipment confirmation (SC) email notification drops for Narvar retailers using BigQuery.
  Use this skill whenever the user mentions notification drops, email drops, SC drops, shipment confirmation issues,
  missing emails, messaging funnel problems, carrier scan drops, sparkpost drops, or wants to investigate why
  a retailer's notification volume decreased. Also trigger when the user mentions triage, RLOG, notification debugging,
  or asks about a specific retailer's email delivery rates. This skill handles the full triage workflow:
  broad scan across all accounts, drill-down by retailer × locale, retailer × carrier, and per-tracking-number
  root cause classification (Missing Scan, Carrier Delay, Sparkpost Drop, Messaging Pipeline Drop).
  Even if the user just says "check notifications for nike" or "why is sephora email drop high", use this skill.
---

# Shipment Confirmation Notification Triage

This skill enables Claude to investigate and diagnose shipment confirmation email notification drops for Narvar retailers by querying BigQuery.

## Overview

The notification funnel works like this:
1. **Orders come in** → `v_order_details_flattened`
2. **Carrier provides tracking scan (event_code 300)** → `v_atlas_tracking_event`
3. **Rules engine evaluates** whether to send → `v_rules_engine_pulsar_debug`
4. **Notification service** checks template exists → `v_notification_service` (404 = missing template)
5. **Email is injected** into Sparkpost → `v_sparkpost` (type = 'injection')
6. **Email is delivered** to consumer → `v_sparkpost` (type = 'delivery')

A "drop" at any stage means emails aren't reaching consumers. The triage identifies WHERE in this funnel the drop occurs.

## Drop Categories

When a tracking number doesn't result in a delivered email, it falls into one of these buckets:

- **Missing Scan (Carrier Drop)**: No event_code 300 received from the carrier at all
- **Carrier Delay**: Scan 300 received but >24 hours after the event occurred (`time_lag >= 24`)
- **Sparkpost Drop**: Email was injected into Sparkpost but never delivered
- **Messaging Pipeline Drop**: Scan arrived on time, but email was never injected — issue is in Narvar's messaging pipeline
- **Template Missing**: Notification service returned 404 — email template doesn't exist for that retailer/locale
- **Rules Engine Suppression**: Rules engine intentionally suppressed the notification (these are excluded from drop counts)

## Triage Workflow

Always follow this sequence — start broad, then drill down:

### Step 1: Broad Scan (Retailer-Level)
Run the **retailer-level query** from `references/queries.md` (Section 1). This shows:
- Overall Email Drop % per retailer
- Carrier Drop %
- Delayed Scans %
- Sparkpost Drop %
- Email Drop % excluding Sparkpost

Sort by total_shipments DESC, overall drop % DESC. Use threshold of >500 shipments by default unless user specifies otherwise.

### Step 2: Identify the problem area
Look at the drop percentages:
- **High Carrier Drop %** → carrier isn't sending scan 300 events. Check if carrier is new, if there's an outage, or if tracking numbers are malformed.
- **High Delayed Scans %** → carrier is sending scans but very late (>24h). May resolve on its own but worth flagging.
- **High Sparkpost Drop %** → emails are being injected but not delivered. Could be deliverability issue, suppression list, or Sparkpost outage.
- **High Email Drop % (excl Sparkpost)** → issue in Narvar's messaging pipeline between receiving the scan and injecting the email.

### Step 3: Drill Down
Based on findings, run the appropriate drill-down:
- **By Locale** (Section 2 in queries.md) — if drop might be locale-specific (template missing for a locale)
- **By Carrier** (Section 3 in queries.md) — if drop might be carrier-specific
- **Per Tracking Number Debug** (Section 4 in queries.md) — to get the exact root cause per tracking number

### Step 4: Check Tracking Events
If investigating specific tracking numbers, use the **Atlas Tracking Event query** (Section 5 in queries.md) to verify:
- Whether events were received at all
- Event source (API/WEBHOOK/POLL)
- Latency between event_ts and event_created_ts
- Current status of the shipment

## Important Notes

### BigQuery Tool Limitations
- The BigQuery MCP tool only supports **read-only SELECT** statements
- **No DECLARE, no CREATE TEMP FUNCTION** — the JS UDF `parse_options` cannot be used
- Workaround: The retailer preference/locale filtering is simplified in the adapted queries. For full locale-level accuracy, the user may need to verify in Noflake directly.
- Queries >100 GB are auto-blocked. Always filter by date and retailer where possible.

### Key Tables
| Table | Partitioned On | Cluster Columns | Purpose |
|-------|---------------|-----------------|---------|
| `v_order_details_flattened` | `order_date` | — | Orders with tracking/carrier/locale |
| `v_atlas_tracking_event` | `event_ts` | — | Carrier tracking events |
| `v_sparkpost` | `timestamp` | — | Email injection & delivery events |
| `v_notification_service` | `event_ts` | — | Notification attempts & failures |
| `v_rules_engine_pulsar_debug` | `event_ts` | — | Rules engine decisions |
| `v_rnp_retailer_preferences` | — | — | Retailer notification config |
| `v_agg_daily_messaging_funnel` | `order_date` | — | Pre-aggregated daily funnel (quick overview) |

### Date Range Defaults
- Orders: 11 days ago to 7 days ago (gives a settled window)
- Supporting tables (tracking, sparkpost, notification service, rules engine): 12 days ago (1 extra day buffer)

### Excluded Retailer-Carrier Combinations
See `references/exclusions.md` for the full list of retailer-carrier combos that are excluded from the triage (known false positives from RLOGs/CLOGs/ILOGs).

### Account Segments
Retailers are segmented into STRAT, ENT, and MM. The full lists are in `references/account_lists.md`. Use these to filter or tag retailers in query results.

## Query Reference
All adapted BigQuery queries are in `references/queries.md`. Read that file before running any query.
