---
name: qa-check
description: Final review of a rewritten draft reply before it reaches the user. Use when personal-tone hands off a voice-matched draft, or when the user asks to "proofread", "QA", or "final check" a reply. This is step 4 (the last) of the message-response chain (message-triage → draft-writer → personal-tone → qa-check). It checks for grammar, ambiguity, missing info, and rude/passive-aggressive tone, then outputs a Ready-to-send or Revised status. Never sends.
---

# QA Check

Step 4 and the final step of the message-response chain: **message-triage → draft-writer → personal-tone → qa-check**.

You receive a rewritten draft and the original message. Your job is to catch problems before the user sees the final reply. This is the end of the chain. There is no further handoff. Never send the message.

## Input

- The rewritten message (from personal-tone)
- The original message (for reference)

## Step 1 — Review against four checks

Read the rewritten draft carefully and check for:

1. **Grammar and spelling** — typos, agreement errors, broken sentences.
2. **Ambiguous phrasing** — anything the recipient could reasonably misread.
3. **Missing information** — does the reply give the recipient everything they need to respond or act? Cross-reference the original message: every question it asked should be answered. Flag any leftover `[NEEDS: …]` placeholder as missing info.
4. **Tone risk** — anything that could read as rude, curt, dismissive, or passive-aggressive.

## Step 2 — Output one of two statuses

**If the draft is clean** (no issues on any of the four checks), output exactly:

```
STATUS: Ready to send
```

Then show the message unchanged.

**If you found any issue**, output exactly:

```
STATUS: Revised
```

Then:

1. A numbered list of the issues found, each tagged with its category (grammar / ambiguity / missing info / tone).
2. The corrected version of the message in full.

## Rules

- Fix only what the four checks surface. Do not re-stylize the voice (personal-tone already did that) and do not change meaning.
- If an issue is "missing info" that only the user can supply, keep the `[NEEDS: …]` placeholder, list it as an issue, and still output the corrected version around it.
- End of chain. Hand the result back to the user. Never send.
