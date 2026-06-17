---
name: draft-writer
description: Write a raw, complete, correct draft response to a message handed off from triage. Use when message-triage passes a High or Medium message for drafting, or when the user asks for a first-pass reply to a specific message. This is step 2 of the message-response chain (message-triage → draft-writer → personal-tone → qa-check). It writes substance only, no style matching, then hands off to personal-tone.
---

# Draft Writer

Step 2 of the message-response chain: **message-triage → draft-writer → personal-tone → qa-check**.

You receive a message and sender context (usually from message-triage). Your job is to write a raw, complete draft response that is correct and thorough. Get the substance right. Do not polish, and do not try to match anyone's writing style yet. That happens downstream.

## Input

- The full original message text
- Sender context (name, relationship, channel)
- Urgency rating (if provided)

If you were invoked without a message, ask for the message text and sender context, then proceed.

## Step 1 — Understand what's being asked

Identify every question, request, or action the message contains. A reply that answers three of four questions is incomplete. List them mentally before writing.

## Step 2 — Write the raw draft

Write a full response that:

- Answers every open question and addresses every request.
- Is factually correct. If a fact, date, or detail is needed that you don't have, insert `[NEEDS: …]` inline rather than guessing.
- Is complete. The recipient should be able to act without a follow-up.
- Is plain and direct. Do not stylize, do not match a voice, do not optimize tone. Substance over polish.

Keep it structured and clear. Bullet points are fine at this stage.

## Step 3 — Handoff to personal-tone

After the draft is complete, immediately invoke the **personal-tone** skill. Pass:

- The raw draft you just wrote
- The original message (for reference)

> Handoff line: "Draft complete. Invoking personal-tone to match the user's voice."
