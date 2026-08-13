---
name: notification-triage-delivered
description: >
  Triage delivered (delivered_standard) email notification drops for Narvar retailers using BigQuery.
  Use this skill whenever the user mentions delivered email drops, ODD drops, delivered notification issues,
  missing delivered emails, delivery confirmation email problems, or wants to investigate why a retailer's
  delivered_standard notification volume dropped. Also trigger when the user asks about delivered email triage,
  retailer × carrier email analysis, locale-level email drops, or per-tracking-number root cause for delivered emails.
  This skill covers the full triage workflow: broad retailer-level scan, drill-down by retailer × carrier,
  retailer × locale, and per-tracking-number debug (classifying drops as Missing Scan, Carrier Delay, Sparkpost Drop,
  or Messaging Pipeline Drop). Even if the user just says "check delivered emails for nike" or
  "why is gap delivered email drop high", use this skill.
---

# Delivered Email Notification Triage

This skill helps diagnose **delivered_standard** email notification drops for Narvar retailers by querying BigQuery.

## Overview — The Delivered Email Funnel

1. **Order placed** → `v_order_details_flattened` (order_date window: typically -19 to -15 days)
2. **Carrier delivers & sends scan event_code 500** → `v_atlas_tracking_event`
3. **Rules engine evaluates** whether to send → `v_rules_engine_pulsar_debug`
4. **Notification service** checks template exists → `v_notification_service` (404 = missing template)
5. **Email injected** into Sparkpost → `v_sparkpost` (type = 'injection')
6. **Email delivered** to consumer → `v_sparkpost` (type = 'delivery')

A drop at any stage means consumers aren't receiving their delivered email. Triage identifies WHERE in the funnel.

## Drop Categories

| Category | Meaning |
|---|---|
| **Missing Scan** | No event_code `500` received from carrier |
| **Carrier Delay** | Scan `500` received but `time_lag >= 24` hours |
| **Sparkpost Drop** | Email injected but never delivered (injection present, delivery absent) |
| **Messaging Pipeline Drop** | Scan arrived on time, but email never injected — Narvar pipeline issue |
| **Template Missing** | Notification service returned 404 — template missing for that retailer/locale |
| **Rules Engine Suppression** | Intentionally suppressed — excluded from drop counts |

> **Key difference from SC triage**: Delivered uses event_code **500** (not 300), and `notification_type = 'delivered_standard'` in Sparkpost/notification service.

## Pre-Triage Exclusions

Before counting drops, these orders are always excluded:
- Specific retailer-carrier combos known to be false positives (see `references/exclusions.md`)
- Tracking numbers with terminal events: `501`, `502`, `503`, `710`, `711` (cancelled/returned)
- Tracking numbers with recent status events (3xx/6xx/7xx/8xx in last 1 day) — still in transit
- Orders with null/empty carrier, tracking number, ship_date, or checkout_locale
- Template-missing locales (404 errors) — excluded so they don't inflate drop %
- Rules-engine-suppressed tracking numbers

## Triage Workflow

Always start broad and drill down. Follow these steps:

### Step 1: Retailer-Level Broad Scan
Run **Section 1** from `references/queries.md`. Shows all retailers with:
- Total Shipments, Total Emails
- Overall Email Drop %
- Carrier Drop % (missing scan 500)
- Delayed Scans %
- Sparkpost Drop %
- Pipeline Drop %

Default thresholds: `>500 shipments`, date window `-19 to -15 days`.

### Step 2: Identify the Problem
| High metric | Likely cause | Action |
|---|---|---|
| Carrier Drop % | Carrier not sending scan 500 | Check carrier events, new carrier onboarding, carrier outage |
| Delayed Scans % | Scan 500 arriving >24h late | Flag to carrier team, may self-resolve |
| Sparkpost Drop % | Injected but not delivered | Deliverability issue, suppression list, Sparkpost outage |
| Pipeline Drop % | Scan OK, email never injected | Narvar messaging pipeline bug, rules misconfiguration |

### Step 3: Drill Down by Carrier
Run **Section 2** (`references/queries.md`) filtered to the retailer and broken out by `carrier_moniker`. Use when:
- Drop is concentrated on one or a few carriers
- Carrier is new or recently changed

### Step 4: Drill Down by Locale
Run **Section 3** (`references/queries.md`) filtered to the retailer and broken out by `locale`. Use when:
- Template missing is suspected for specific locales
- Drop started after a new locale was onboarded
- Retailer sells internationally

### Step 5: Per-Tracking-Number Debug
Run **Section 4** (`references/queries.md`) to get per-tracking-number root cause classification. Use when:
- You need to share specific examples with the retailer or carrier
- The high-level metrics don't clearly point to one cause
- User asks "give me specific tracking numbers that dropped"

Can optionally filter by `drop_due_to` value to focus on one category.

### Step 6: Check Tracking Events (Optional)
Run **Section 5** (`references/queries.md`) to inspect raw tracking events for a specific tracking number. Use when:
- Investigating whether scan 500 was ever received
- Checking latency of delivery scans
- Verifying event source (API vs POLL)

## BigQuery Tool Limitations

- **Read-only SELECT only** — no `DECLARE`, no `CREATE TEMP FUNCTION`
- The JS UDF `parse_options` cannot run in the MCP tool — locale notification preference filtering is simplified
- For exact locale filtering, user may need to verify in Noflake
- Always filter by date and retailer to keep query costs down

## Key Tables

| Table | Partition | Purpose |
|---|---|---|
| `analytics.v_order_details_flattened` | `order_date` | Orders with tracking/carrier/locale |
| `analytics.v_atlas_tracking_event` | `event_ts` | Carrier tracking events (scan 500 = delivered) |
| `analytics.v_sparkpost` | `timestamp` | Email injection & delivery events |
| `analytics.v_notification_service` | `event_ts` | Notification attempts & failures (404 = missing template) |
| `analytics.v_rules_engine_pulsar_debug` | `event_ts` | Rules engine decisions / suppression |
| `analytics.v_rnp_retailer_preferences` | — | Retailer notification config / locale setup |

## Default Date Ranges

- **Orders**: `-19 days` to `-15 days` from current date (settled delivery window)
- **Supporting tables** (tracking, sparkpost, notification service, rules engine): `-19 days` (same start, 1 extra day buffer sometimes used)
- Adjust with `{FROM_DATE}` / `{TO_DATE}` parameters in queries

## Query Reference

All queries are in `references/queries.md`. Always read that file before running any query.
Exclusion list is in `references/exclusions.md`.
