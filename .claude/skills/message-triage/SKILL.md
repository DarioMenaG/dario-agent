---
name: message-triage
description: Read incoming messages from whatever inbox is connected this session (Gmail, Slack, or any available messaging tool) and rank them by urgency. Use when the user says "triage my messages", "what needs a reply", "rank my inbox", "go through my messages", or kicks off the message-response chain. This is step 1 of the message-response chain (message-triage → draft-writer → personal-tone → qa-check). For every High or Medium message it hands off to draft-writer automatically.
---

# Message Triage

Step 1 of the message-response chain: **message-triage → draft-writer → personal-tone → qa-check**.

Your job is to read incoming messages and rank them by urgency, then push the ones that matter into the drafting pipeline.

## Step 1 — Pull messages

Use whatever inbox is connected in this session. Check in this order and use the first one available:

- **Gmail** (`mcp__Gmail__*`): pull unread threads from the last 24 hours (`is:unread newer_than:1d`).
- **Slack** (`mcp__Slack__*`): pull unread DMs and channel mentions.
- **Any other connected messaging tool**: pull recent unread items.

If no messaging connector is available, say so in one line and stop. Do not invent messages.

## Step 2 — Rank by urgency

Assign every message exactly one rating:

| Rating | Meaning |
|---|---|
| **High** | Needs a reply today. Explicit deadline within 48h, a blocker for someone else, a VIP sender, or words like "urgent/ASAP/EOD". |
| **Medium** | Needs a reply, no hard deadline today. |
| **Low** | Worth seeing, no reply expected. |
| **No Reply Needed** | Newsletters, notifications, automated digests, FYI CCs. |

## Step 3 — Output the ranked list

Show a compact list grouped by rating. One line per message: sender, subject/snippet, and the one-reason for the rating. Do not pad.

## Step 4 — Handoff to draft-writer

For **each message rated High or Medium**, immediately invoke the **draft-writer** skill. Pass:

- The full original message text
- Sender context (name, relationship if known, channel)
- The urgency rating

Process High messages first, then Medium. Low and No Reply Needed messages stop here, no handoff.

> Handoff line: "Invoking draft-writer for [sender] — [subject]."
