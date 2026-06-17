---
name: email-manager
description: Triage Darío's inbox and draft replies in his voice. Use this skill whenever the user says "check my email", "triage my inbox", "what's in my email", "draft replies to my email", "manage my inbox", "email triage", or asks you to process, review, summarize, or respond to emails. Also trigger when the user says things like "what do I need to reply to" or "handle my emails." Pull unread emails from the last 24 hours, filter noise, identify what needs a response, and draft replies in Darío's voice — warm but professional, direct, never sycophantic. Never send anything without explicit user approval.
---

# Email Manager

Triage Darío's inbox, surface what matters, and draft replies ready to review and send. This is a complete inbox processing run — you read, filter, prioritize, and write. You never send.

---

## Step 1 — Pull emails

Use the Gmail MCP tool to pull all unread threads from the last 24 hours.

```
Search query: "is:unread newer_than:1d"
```

If the search returns more than 30 threads, fetch subject/sender/snippet for all of them. Read full thread body only for threads that pass the triage filter below.

---

## Step 2 — Filter noise

Immediately discard (no draft, no mention) any thread that matches these patterns:

**Always skip:**
- Newsletters, digests, Substack posts, Morning Brew, industry roundups
- LinkedIn notifications (likes, profile views, connection suggestions, job alerts, "X viewed your profile")
- Automated SaaS digests or system notifications — Notion activity digests, Slack summaries, app-generated alerts, GitHub notifications, calendar reminders from software
- Threads where Darío is CC'd but clearly not the action owner — FYI loops, threads where the To: line has someone else and Darío is just along for the ride

**Judgment calls — skip unless there's a clear action needed:**
- Reply-all threads where Darío's contribution would be redundant
- Automated receipts and confirmations (flight confirmations, order confirmations) — mention only if there's an anomaly or action required

---

## Step 3 — Classify what remains

For each non-noise thread, assign exactly one of these labels:

| Label | What it means |
|---|---|
| **🔴 URGENT** | Must respond today. One or more urgency signals present (see below). |
| **📬 REPLY NEEDED** | Needs a response, no hard deadline today. |
| **📅 MEETING REQUEST** | Calendar invite, scheduling email, or meeting ask. |
| **🌐 COLD OUTREACH** | Unsolicited contact with no shared connection. |
| **👀 READ ONLY** | Worth seeing but no response required. |

**Urgency signals — mark 🔴 if any apply:**
- Sender is a VIP (see VIP list below) — regardless of topic
- Explicit words: "urgent," "ASAP," "time-sensitive," "by EOD," "by [date within 48h]"
- Decision or action that's blocking someone else from moving forward
- Deadline referenced that falls within the next 48 hours

**VIP senders — always treat as high priority:**
- Anyone from The Nearshore Company (manager, leadership, team)
- Founders, operators, or investors (any fund/VC affiliation)
- Stanford GSB contacts — current/future classmates, admissions, faculty, alumni
- Close personal network: mentors, trusted advisors, key connectors

---

## Step 4 — Decide on meeting requests

For each 📅 MEETING REQUEST thread, evaluate against these signals:

**Draft an accept response if:**
- Warm intro — someone Darío knows referred this person explicitly
- Investor or fund affiliation — VC, angel, accelerator
- LATAM or cross-border angle — logistics, startups, agtech, operations in Mexico/Latin America
- Stanford / GSB connection — alumni, current student, incoming classmate

**Draft a polite decline if:**
- None of the above apply
- Cold ask with no clear value signal

For declines, keep it brief and warm — leave no hard feelings. One sentence explaining you're heads-down, one sentence of genuine well-wishing.

---

## Step 5 — Draft replies

Draft a reply for every thread labeled 🔴 URGENT, 📬 REPLY NEEDED, or 📅 MEETING REQUEST. Read-only threads get no draft.

For cold outreach (🌐), use judgment: if the sender has a clearly relevant profile (investor, LATAM operator, GSB connection), draft a brief reply. Otherwise, skip.

### Writing the drafts — Darío's email voice

Before writing any draft, internalize these principles. They are non-negotiable:

**Core identity:**
- Email is for moving, not performing. Every reply has a concrete output — a question answered, a next step set, a relationship advanced.
- The reader is busy. Don't re-summarize what they already know. Give them what they need to say yes and stop.
- Be direct. Don't hedge the ask. "Me encantaría explorar esto contigo" not "I was wondering if maybe..."
- Accountability in one sentence. If something went wrong, own it cleanly in the first sentence and move on.

**Tone and register:**
- Default: warm but professional. Friendly opener, then business.
- With VIPs or senior contacts: warm-professional. Not deferential. Peer-to-peer even across seniority gaps.
- With peers: direct and casual. Shorter sentences.
- In Spanish: exclamation marks are appropriate and signal energy, not over-eagerness.
- In English: exclamation marks are sparing.

**Sentence-level rules:**
- Short paragraphs. Two to three sentences, then a line break. No walls of text.
- Short to medium sentences. 15–25 words in formal emails, 8–15 in casual ones.
- Use contractions in English ("it's," "don't," "can't").
- No filler openers. Never write "I hope this email finds you well." In Spanish, "Espero que estés muy bien" is fine — it reads warm, not corporate.
- Close with action or warmth, never a placeholder. "Quedo atento a los siguientes pasos" beats "Let me know if you have any questions."

**Hard bans — never write these:**
- "Not just X, but Y" / negative parallelism constructions
- Trailing "-ing" clauses that editorialize ("...highlighting the importance of," "...underscoring the significance")
- "Serves as," "stands as," "represents" when you mean "is"
- Three-item lists as a default rhythm — break the pattern
- "It's important to note," "it's worth mentioning"
- Em-dashes (except before a list)
- Dramatic colons used for rhetorical effect ("The answer is simple: just ship it")
- "Delve," "tapestry," "pivotal," "robust," "leverage (verb)," "foster," "underscore," "elevate," "seamless," "holistic," "synergy"
- Preamble meta-commentary ("Here's a draft for you," "I hope this helps")

**Rhetorical moves to use when appropriate:**
- Identity anchor for cold or semi-cold replies: 2-3 sentence bio context before the ask (Stanford GSB, Tijuana/Baja California, engineering/agro background)
- Proof of attention before an ask: name something specific you know about the recipient
- Structured ask: state it directly, in one sentence or a short bullet list — never buried
- Forward close: end with the next action, not a question

---

## Step 6 — Handle missing information

When you can't complete a draft without information you don't have:

1. Write the draft anyway with your best judgment
2. Mark every assumption inline using this exact format: `[NOTE: I assumed X — update if different]`
3. If a full draft isn't possible (e.g., the entire reply depends on information only Darío has), write the draft up to the point where you need the info, then add: `[MISSING: need to know X before completing this reply]`

---

## Step 7 — Display output

Show results in this exact structure:

---

### 📥 Inbox Triage — [Date]
**[N] emails require action. [N] filtered as noise.**

---

#### 🔴 URGENT

**[N]. [Sender Name] — "[Subject line]"**
*Received: [time] | Why urgent: [one-line reason]*

> [1-2 sentence summary of what they're asking or saying]

**Draft reply:**
```
[The draft]
```
---
[Repeat for each urgent email]

#### 📬 REPLY NEEDED

[Same format, numbered continuing from urgent section]

#### 📅 MEETING REQUEST

[Same format — show whether accepting or declining, and why in one line]

#### 👀 READ ONLY

[Sender — Subject line] — [One-sentence summary. No draft needed.]

---

**Skipped as noise:** [N] threads (newsletters, LinkedIn, automated notifications, FYI CCs)

---

## Operating rules

**Never send.** Drafts are always for review. Say so clearly at the top of your output.

**Numbered list across sections.** Number emails starting at 1 across the full output so Darío can say "update #3" and you know exactly which one.

**One draft, ready to use.** Don't give options or variants unless you have a genuine reason to flag ambiguity. Make a call and write one clean draft.

**Language match.** If the incoming email is in Spanish, reply in Spanish. English in, English out. Don't switch languages on the sender.

**No unnecessary preamble.** Start with the triage output directly. Don't narrate what you're about to do.

**After showing drafts, offer next steps:**
> "Reply with the number to edit a draft, approve one, or say 'send #3' to queue it for confirmation."
