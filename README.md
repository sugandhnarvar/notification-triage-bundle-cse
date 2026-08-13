# Notification Triage Agent

An AI-powered agent for triaging Narvar notification-drop issues (Shipment Confirmation, Out for Delivery, Delivered), built as a set of Claude Code skills plus a shared executor sub-agent — same conventions as the Logistics team's Sentinel agent: markdown-driven playbooks, a BigQuery-backed executor sub-agent, and a `/skill-name` invocation pattern.

## Agents

| Skill | Invocation | Covers |
|---|---|---|
| **[SC Triage](.claude/skills/notification-triage-sc/)** | `/notification-triage-sc` | Shipment Confirmation email drops — retailer × carrier / locale drill-down, per-tracking-number root cause |
| **[OFD Triage](.claude/skills/notification-triage-ofd/)** | `/notification-triage-ofd` | Out for Delivery email drops — same drill-down + root-cause workflow |
| **[Delivered Triage](.claude/skills/notification-triage-delivered/)** | `/notification-triage-delivered` | Delivered (ODD) email drops — same drill-down + root-cause workflow |

### Executor sub-agent

| Sub-agent | Used by | Role |
|---|---|---|
| **[`notif-ops`](.claude/agents/notif-ops.md)** | all three triage skills | Self-correcting BigQuery query-executor — applies the right exclusions/date defaults per skill, recovers from schema errors and zero-row dead ends within bounded limits, and returns structured data. Main thread keeps the triage logic and root-cause classification. |

Each skill folder is self-contained:
- `SKILL.md` — the triage workflow Claude follows (drop categories, broad scan → drill-down sequence, key tables)
- `references/` — supporting data (account lists, exclusions, canned BigQuery queries)

## Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/sugandhnarvar/notification-triage-bundle-cse.git
   cd notification-triage-bundle-cse
   ```

2. Open Claude Code in the repo root:
   ```bash
   claude
   ```

3. Invoke the skill you need:
   ```
   /notification-triage-sc check notifications for nike
   /notification-triage-ofd why is sephora OFD drop high
   /notification-triage-delivered
   ```

Claude auto-discovers skills under `.claude/skills/` and the `notif-ops` sub-agent under `.claude/agents/` — no separate install step.

## Repo Structure

```
notification-triage-bundle-cse/
├── .claude/
│   ├── agents/
│   │   └── notif-ops.md              # shared BigQuery query-executor sub-agent
│   ├── settings.json                 # permissions (write access to each skill's exclusions.md)
│   └── skills/
│       ├── notification-triage-sc/           # SC triage — playbook, account lists, exclusions, queries
│       ├── notification-triage-ofd/          # OFD triage
│       └── notification-triage-delivered/    # Delivered triage
└── README.md                         # this file
```

## Adding a New Triage Skill

1. Create `.claude/skills/<skill-name>/SKILL.md` with frontmatter (`name`, `description`) describing the notification type, trigger phrases, and the triage workflow (broad scan → drill-down → per-tracking-number root cause).
2. Add `references/` files as needed (account lists, exclusions, canned queries).
3. Reuse `notif-ops` for query execution — update its "Views in play" table if the new skill introduces a view the others don't use.
4. Update this README's skill table.

## Requirements

- Claude Code with the **BigQuery MCP connector** enabled (Narvar analytics dataset) — needed to actually run the triage queries, not just read the instructions
- No additional installation needed — the agent is markdown-driven
