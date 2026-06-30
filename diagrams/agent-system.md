# Agent System

Overview of Django, the Chief of Staff orchestrator, and the subagents it delegates to.
The subagents below are placeholders for the architecture I chose and will build shortly.
Skills in `.claude/skills/` and the slash commands in `.claude/commands/` are attached to
the subagent that relies on them. Input the orchestrator passes in is on the arrow into each
subagent; the deliverable handed back is on the arrow returning to the orchestrator.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 150, "rankSpacing": 340, "htmlLabels": true}}}%%
flowchart TD
  orch["django-orchestrator<br/>Chief of Staff: routes triggers,<br/>enforces ask-vs-act,<br/>updates the Kanban board"]

  cal["calendar-brief<br/>owns read-only<br/>calendar rundown"]
  news["news-researcher<br/>owns weekly<br/>AI news research"]
  inb["inbox-triage<br/>owns Gmail triage<br/>and reply drafts"]
  scout["startup-scout<br/>owns weekly<br/>startup scouting"]
  wiki["wiki-keeper<br/>owns wiki ingest,<br/>lint, query, weekly update"]

  %% forward (input) edges declared first: orchestrator -> subagent
  orch -->|"date +<br/>scope"| cal
  orch -->|"week +<br/>sources"| news
  orch -->|"inbox<br/>window"| inb
  orch -->|"stage, region,<br/>vertical"| scout
  orch -->|"topic /<br/>question"| wiki

  %% return (output) edges: subagent -> orchestrator
  cal -->|"day<br/>brief"| orch
  news -->|"5-item<br/>digest"| orch
  inb -->|"triage +<br/>drafts"| orch
  scout -->|"up to 5<br/>startups"| orch
  wiki -->|"diffs, lint,<br/>pointers"| orch

  %% skills attached to each subagent with dotted lines
  cal -.- cal_s["/morning<br/>(part 1)"]
  news -.- news_s["/news"]
  inb -.- inb_s["/morning<br/>(part 2)"]
  scout -.- scout_s["/startups"]
  wiki -.- wi["wiki-ingest"]
  wiki -.- wl["wiki-lint"]
  wiki -.- wq["wiki-query"]
  wiki -.- ww["/weekly-wiki-update"]
```
