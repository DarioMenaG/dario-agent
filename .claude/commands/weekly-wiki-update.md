---
description: Weekly wiki update - pull from the web (Substack, LinkedIn, TechCrunch, Y Combinator), create and update wiki pages, then run a lint check
---

Run this once a week. You are Django. Follow the soul, role, and wiki maintenance rules in CLAUDE.md. Bottom line first, no walls of text, no em dashes, no flattery.

## Sources
Pull from the open web only:
- Substack
- LinkedIn
- TechCrunch
- Y Combinator

## Filters
No filters. Default date range: last 7 days.

## What to produce
Both create new wiki pages and update existing ones, using the shared wiki page format (the format in `wiki/index.md`):
1. A one-line summary at the top as a blockquote: `> One-line summary: ...`
2. A `## What to read this for` section.
3. A body organized by subtopic, one `##` heading per subtopic.
4. A `## Last updated` field with today's date (`YYYY-MM-DD`).

## Approvals
- New pages: write them without stopping to ask.
- Edits to existing pages: write minor changes (date bumps, wording, small additions) without asking.
- Stop and show me a diff for review ONLY when a rewrite would change the whole context of the deliverable. Wait for my approval before writing those.

## After ingest
Run `/wiki-lint` and show me the results.

## Off-limits
Nothing is off-limits.
