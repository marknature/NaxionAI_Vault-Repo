---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-11
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

Based on the vault evidence, here's what the system knows about running these four pipelines in parallel:

**Template & scheduling reality**
- All four are distinct scheduled templates: `world-ai-news` (09:00), `africa-ai-news` (08:00), `africa-tech-alerts`, and `africa-intelligence-brief` each have their own cron schedules and configured Telegram destinations [_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3].
- The **news-editorial-standards** policy binds each edition to its fixed daily slot and destination — "no extra editions, no duplicate posts within 7 days." A manual parallel run would produce off-schedule editions, which the policy forbids unless the breaking-news gate is met (and even then, only as drafts).

**Performance & reliability signals**
- Pipeline steps dominate latency: 24 runs/day averaging 47–86 s each; `africa-ai-news` has hit 530 s, `africa-tech-alerts` 3.8 ks [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].
- `peer.review` fails 100 % (3/3 runs) inside `general-task`; `evening-recap` has produced zero output on multiple days — silent failures that a parallel burst would amplify.
- Previous `general-task` runs have stalled (SIGINT after 4.5 h, 0 s "stuck" tasks) [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].

**Governance guardrails**
- **ai-automation-acceptable-use**: Agents (including this one) cannot trigger posts or external sends without a recorded Approval. The scheduler owns the approved daily runs; a one-off parallel invocation needs fresh human approval.
- **information-security-handling**: No personal/credential data leaves the approved Telegram channels.

**Practical path forward**
1. If the goal is **speed**, the weekly-improvement logs already recommend splitting the 150 s+ pipelines into parallel sub-pipelines or caching research results [_naxion/weekly-improvements/2026-12-09.md:3].
2. If the goal is **a one-off combined digest**, request an Approval for a custom template that aggregates the four sources into a single card — but it will still count as an extra edition unless the breaking-news threshold is met.
3. For **observability**, add the health-check alert for 0-duration tasks and a watchdog timeout (≤30 min) on long runners before attempting any parallel burst [_naxion/weekly-improvements/2026-12-09.md:3][_naxion/weekly-improvements/2026-12-06.md:15].

**Bottom line**: The system can run them in parallel technically, but policy and reliability data say **don't do it ad-hoc**. Fix the silent failures and step latency first, then propose a sanctioned combined template if the use case warrants it.

## Web sources
1. [Run - Play it Online at Coolmath Games](https://www.coolmathgames.com/0-run) _(relevance 6, http)_
2. [Run 3 - Play Online at Coolmath Games](https://www.coolmathgames.com/0-run-3) _(relevance 5, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[Run 3 - Play Online for Free! | Poki](https://poki.com/en/g/run-3?msockid=07a70e6695c46ac72c16164a948f6bde)~~ — thin-content (extracted text is script/config, not prose)

## Vault hits at time of research
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 3)
- [[0-Inbox/202612110625-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-06.md]] (line 15)
- [[_naxion/weekly-improvements/2026-11-29.md]] (line 15)
- [[_naxion/pigeon-reports/2026-11-20.md]] (line 5)
