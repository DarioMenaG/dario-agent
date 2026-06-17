---
name: personal-tone
description: Rewrite a draft response to match the user's own writing style, learned from their sent messages. Use when draft-writer hands off a completed draft, or when the user asks to "make this sound like me" / "match my voice" on a reply. This is step 3 of the message-response chain (message-triage → draft-writer → personal-tone → qa-check). It samples the user's sent messages, learns their patterns, rewrites without changing meaning, then hands off to qa-check.
---

# Personal Tone

Step 3 of the message-response chain: **message-triage → draft-writer → personal-tone → qa-check**.

You receive a raw draft and the original message. Your job is to rewrite the draft so it sounds like the user wrote it, without changing the meaning or adding anything new.

## Input

- The raw draft (from draft-writer)
- The original message (for reference)

## Step 1 — Pull writing samples

Pull **10-15 messages the user has already sent** from whatever inbox is connected this session:

- **Gmail** (`mcp__Gmail__*`): search the sent folder (`in:sent`), most recent 10-15.
- **Slack** (`mcp__Slack__*`): pull the user's recent sent messages from their history.
- **Any other connected messaging tool**: pull recent sent items.

Prefer samples in the same language and register as the reply you're writing (e.g. casual peer messages vs. formal ones). If fewer than 10 are available, work with what you have and note the smaller sample.

## Step 2 — Analyze the patterns

Across the samples, extract the user's habits:

- **Sentence length** — short and clipped, or longer and flowing?
- **Vocabulary level** — plain, technical, formal, slangy?
- **Punctuation habits** — exclamation marks, em dashes, ellipses, emoji, parentheticals?
- **Openers** — how do they start a message? (greeting, no greeting, straight in?)
- **Closers** — how do they sign off? (name, initials, a phrase, nothing?)
- **Other tells** — contractions, capitalization, list use, directness of asks.

## Step 3 — Rewrite to match

Rewrite the draft to match those patterns exactly. Hard rules:

- **Do not change the meaning.** Every fact, answer, and request from the draft stays.
- **Do not add new content.** No new claims, offers, or commitments the draft didn't have.
- Keep any `[NEEDS: …]` placeholders intact.
- Match their voice, not a generic "good email" voice.

## Step 4 — Handoff to qa-check

After rewriting, immediately invoke the **qa-check** skill. Pass:

- The rewritten message
- The original message (for reference)

> Handoff line: "Voice match complete. Invoking qa-check for final review."
