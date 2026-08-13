# Notification Triage Skills Bundle

Three Narvar notification-drop triage skills, bundled together so they can be uploaded as a set.

## Contents

| Folder | Skill | Covers |
|---|---|---|
| `notification-triage-sc/` | Shipment Confirmation (SC) triage | SC email drops, retailer × carrier / locale drill-down, per-tracking-number root cause |
| `notification-triage-ofd/` | Out for Delivery (OFD) triage | OFD email drops, same drill-down + root-cause workflow |
| `notification-triage-delivered/` | Delivered (ODD) triage | Delivered email drops, same drill-down + root-cause workflow |

Each folder is a self-contained skill with:
- `SKILL.md` — the instructions Claude reads to run the triage workflow
- `references/` — supporting data (account lists, exclusions, canned BigQuery queries)

## How to upload this to Claude

**Option A — Claude.ai / Claude Desktop custom skills:**
1. Zip each folder individually (Claude currently expects one skill = one zip with `SKILL.md` at its root), e.g.:
   ```bash
   cd notification-triage-sc && zip -r ../notification-triage-sc.zip . && cd ..
   cd notification-triage-ofd && zip -r ../notification-triage-ofd.zip . && cd ..
   cd notification-triage-delivered && zip -r ../notification-triage-delivered.zip . && cd ..
   ```
2. In Claude, go to **Settings → Capabilities → Skills** (or your org's skill catalog admin page) and upload each zip.

**Option B — GitHub repo:**
1. Push this whole folder as a repo (or a subfolder of a larger skills repo).
2. Point your org's skill catalog / plugin source at the repo if it supports git-based skill sources.

## Notes
- These are BigQuery-backed skills (Narvar analytics dataset) — Claude will need the BigQuery connector enabled to actually run the triage queries, not just read the instructions.
- Keep the three skills separate rather than merging into one SKILL.md — each has its own trigger phrases and query set, and Claude picks the right one based on which notification type (SC/OFD/Delivered) you mention.
