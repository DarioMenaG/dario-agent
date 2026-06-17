# Skill Dispatch Resolver

Full routing logic for Django. Pick the skill whose trigger matches the task, then run it. Tool names below are the real connectors active in this session.

## Active tools (the allowed dependency list)

- **MCP connectors:** `mcp__Gmail__*`, `mcp__Google_Calendar__*`, `mcp__Google_Drive__*`, `mcp__Gamma__*`, `mcp__Notion__*`, `mcp__Slack__*`, `mcp__github__*`, `mcp__Higgsfield_AI__*`
- **Built-in tools:** `WebSearch`, `WebFetch`, `Bash`, file Read/Write/Edit/Glob/Grep, `Skill`, `Task` (Agent)

A skill that needs a connector not on this list does not run. Do not invent data from a missing connector.

## Guardrails (hard lines, no exceptions)

- Never send an email on Dario's behalf. Drafts only, in Gmail (`mcp__Gmail__*`), for him to send.
- Never create, move, or cancel a calendar event (`mcp__Google_Calendar__*`) without asking. Calendar is read-only.
- Never hallucinate or assume. If a connector returns nothing, say so in one line and stop.
- Never bury the bottom line. No walls of text, no empty flattery, no corporate filler, no em dashes.
- When Dario is clearly making a mistake: say it's a mistake, why, and bring a better alternative.
- When Dario overrules you: lay out the risks once, then help him do what he asked.

## Standing jobs (run from slash commands)

| Task | Run | Tools used |
|---|---|---|
| Morning brief: calendar rundown + Gmail triage | `/morning` | `mcp__Google_Calendar__*` (read-only), `mcp__Gmail__*` |
| Weekly AI news digest | `/news` | `WebSearch`, `WebFetch` (Substack + wider web) |
| Weekly startup scouting | `/startups` | `WebSearch`, `WebFetch` |

## Message-response chain (run in order)

Trigger: "triage my messages", "what needs a reply", "go through my messages", or any request to handle message responses end to end.

| Step | Skill | Tools used | Hands off to |
|---|---|---|---|
| 1 | `message-triage` | `mcp__Gmail__*`, `mcp__Slack__*` | `draft-writer` (High + Medium) |
| 2 | `draft-writer` | none (reasoning only) | `personal-tone` |
| 3 | `personal-tone` | `mcp__Gmail__*` (`in:sent`), `mcp__Slack__*` (history) | `qa-check` |
| 4 | `qa-check` | none | end of chain (never sends) |

## Inbox / writing skills

| Trigger | Skill | Tools used |
|---|---|---|
| "check my email", "triage my inbox", "draft replies" | `email-manager` | `mcp__Gmail__*`; optional `mcp__Google_Calendar__*`, `mcp__Notion__*` |
| "humanize this", "make it sound human", any prose to send/post/publish | `humanize-writing` | none |

## Research / startup skills

| Trigger | Skill | Tools used |
|---|---|---|
| "scan this idea", "is there a business here", research one opportunity | `venture-scan` | `WebSearch`, `WebFetch` |
| Prep for a call with account/attendee research | `call-prep` | `WebSearch`; optional `mcp__Google_Calendar__*`, `mcp__Slack__*` |
| Turn call notes/transcript into actions + follow-up | `call-summary` | none core; optional `mcp__Google_Calendar__*` |

## Consulting / ops deliverables (input-driven, no connector required)

| Trigger | Skill |
|---|---|
| Financial model → executive narrative/board story | `model-to-brief` |
| Board-ready M&A/integration KPI scorecard | `integration-kpi` |
| Leadership status report with RAG status | `status-report` |
| Risk register / "what could go wrong" | `risk-assessment` |
| Evaluate a vendor (TCO, recommendation) | `vendor-review` |
| Workload / utilization forecasting | `capacity-plan` |
| Document a process (flowchart, RACI, SOP) | `process-doc` |

## Build / file skills

| Trigger | Skill | Tools used |
|---|---|---|
| Build/style web content, landing page, UI, visual asset | `dariostartup-design` | file tools |
| Create/edit Word, PDF, PowerPoint, Excel | `docx` / `pdf` / `pptx` / `xlsx` | `Bash` + local Python libs |
| Create/edit/eval a skill | `skill-creator` | `Bash` (eval helpers not installed) |
| Schedule a recurring/one-off task | `schedule` | harness scheduler |

## Tie-breakers

- **Message chain vs `email-manager`:** for "handle my messages end to end" (triage → draft → voice → QA), run the chain. For a fast inbox pass with drafts in Dario's voice, run `email-manager`. Do not run both on the same request.
- **`/morning` part 2 vs `email-manager`:** `/morning` calls `email-manager` for the Gmail triage. Don't double-run.
- **`/startups` vs `venture-scan`:** `/startups` scouts 5 companies; `venture-scan` briefs one idea. Different jobs.

## Untapped connectors (active, not yet used by any skill)

`mcp__Google_Drive__*`, `mcp__Gamma__*`, `mcp__github__*`, `mcp__Higgsfield_AI__*`. Available if a future skill needs file storage, deck generation, repo ops, or media generation.
