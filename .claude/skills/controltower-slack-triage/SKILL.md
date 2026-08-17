---
name: controltower-slack-triage
description: >
  Monitor the #controltower Slack channel, identify incoming questions about email notification drops
  (Shipment Confirmation / SC, Out-for-Delivery / OFD, Delivered), and answer them by running the
  matching notification-triage-sc, notification-triage-ofd, or notification-triage-delivered skill
  against BigQuery, then offer to post the answer back as a Slack reply. Use this skill whenever the
  user says "check controltower", "check the controltower channel", "review controltower queries",
  "what's being asked in controltower", "triage controltower", "respond to controltower", or asks
  Claude to monitor/answer questions posted in the controltower Slack channel. Even if the user just
  says "check controltower" with no other detail, use this skill — don't just read the channel and
  stop; it must also classify each query and run the appropriate notification triage skill.
---

# ControlTower Slack Triage

Reads unanswered questions from the **#controltower** Slack channel, figures out which notification
funnel (SC / OFD / Delivered) each question is about, runs the matching triage skill against
BigQuery, and drafts an answer — posting it back to the thread only after the user confirms.

This skill is an orchestrator. It does not contain its own BigQuery logic — it always defers to:
- `notification-triage-sc` (Shipment Confirmation drops)
- `notification-triage-ofd` (Out-for-Delivery drops)
- `notification-triage-delivered` (Delivered drops)
Read the matching skill's SKILL.md in full before running its workflow. Do not shortcut with a
one-off query written from memory.

---

## Step 1 — Find the channel

Use `Slack:slack_search_channels` with query `controltower` to resolve the channel ID. If more than
one channel matches (e.g. a private variant), prefer the exact name `controltower` and confirm with
the user if it's ambiguous.

## Step 2 — Pull recent messages

Use `Slack:slack_read_channel` on that channel ID. Default window: since the last time this skill was
run in this conversation, or the **last 24 hours** if there's no prior run to anchor to. Increase the
window only if the user asks for a longer lookback (e.g. "check controltower since Monday").

For each top-level message, also check `Slack:slack_read_thread` if it has replies, so you don't
re-answer something a human or bot already resolved.

## Step 3 — Filter to actual queries

Keep a message only if it reads as a question needing investigation — e.g. "why is X's SC drop
high", "any idea why nike OFD emails are missing", "delivered email volume dropped for gap". Skip:
- Status updates, acks, "thanks!", emoji-only replies
- Messages that already have a substantive reply in-thread
- Messages clearly outside SC/OFD/Delivered scope (e.g. CTR/tracking-coverage or order-data
  questions — this skill does not cover those; say so rather than guessing at an answer)
If nothing qualifies, tell the user "nothing new in #controltower needs a response" and stop.

## Step 4 — Classify each query

Route by keyword, same triggers each triage skill's own description uses:

| Signal in message | Route to |
|---|---|
| "SC", "shipment confirmation", "ship conf" | `notification-triage-sc` |
| "OFD", "out for delivery", "out-for-delivery" | `notification-triage-ofd` |
| "delivered email", "ODD", "delivery confirmation" | `notification-triage-delivered` |

If a message is genuinely ambiguous (doesn't clearly name a funnel — e.g. just "emails are down for
nike"), don't guess. Either check whether the thread has follow-up context that clarifies it, or
surface it to the user and ask which funnel they mean before running anything.

Extract from the message: retailer name(s), and any date range mentioned (default to that triage
skill's own default window if none given).

## Step 5 — Run the matching triage skill

For each classified query, open the relevant skill's SKILL.md (`notification-triage-sc`,
`notification-triage-ofd`, or `notification-triage-delivered`) and follow its workflow exactly —
broad scan → identify problem area → drill down → per-tracking-number root cause as needed — scoped
to the retailer(s) named in the Slack message.

If multiple Slack messages route to the same skill, it's fine to batch them into one set of
queries rather than repeating the broad scan from scratch each time.

## Step 6 — Present findings, then offer to reply

For each query, first show the user in chat:
- The original Slack message (author, channel, permalink if available, and a paraphrase — never
  quote it verbatim beyond a short fragment)
- The root-cause finding from the triage skill
- A drafted reply, written concisely for Slack (short, plain, no walls of text; use the retailer name,
  the drop %, and the root cause bucket, e.g. "Looked into this — Nike's SC drop is mostly Carrier
  Delay (X%), not a real outage. Details: ...")
Then ask the user to confirm before posting. **Never call `Slack:slack_send_message` without an
explicit go-ahead in chat for that specific reply** — a general "check controltower" request is not
pre-authorization to post. Post with `thread_ts` set to the original message's timestamp so it lands
as a threaded reply, not a new channel message.

If the user approves some replies but not others, only send the approved ones.

## Edge cases

- **No retailer named in the query** → ask the user (or check the thread) rather than assuming.
- **Query spans more than one funnel** (e.g. mentions both SC and OFD) → run both triage skills and
  combine into one reply.
- **Triage comes back inconclusive** (no clear root cause) → say so plainly in the drafted reply
  rather than forcing a bucket; still offer to post an honest "still investigating, here's what we
  ruled out" reply.
- **Channel has a high volume of unrelated chatter** → only surface genuine SC/OFD/Delivered
  questions; don't summarize the whole channel.
