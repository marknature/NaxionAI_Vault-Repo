---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-11
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

Based on the vault evidence, running these four news pipelines in parallel has been researched repeatedly but **execution is not within my capabilities** — I'm a research synthesiser, not a task runner. Here's what the evidence shows:

**Template & scheduling context**
- Multiple custom-run templates exist for this exact parallel grouping (e.g., `2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i` and variants) [_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3][_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilrrn1.md:3]
- Inbox notes confirm this as a recurring research request since at least 2026-11-30 [0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2]

**Performance & reliability signals**
- Pipeline steps dominate runtime: 24 runs/day at 47–86s each; `africa-ai-news` once hit 530s, `africa-tech-alerts` 3798s avg (1 run) [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15]
- Silent failures occur: `peer.review` fails 100% (3/3), `evening-recap` produces zero output on multiple days, `insights:general-task` stalls [_naxion/weekly-improvements/2026-12-06.md:15]
- Weekly audits recommend splitting long pipelines into parallel sub-agents or trimming heaviest steps (e.g., `board:md-weekly` at 1637s) [_naxion/weekly-improvements/2026-11-29.md:15]

**Governance constraints**
- News Editorial Standards Policy: daily editions post once at scheduled times (Africa 08:00, World 09:00, SI 09:30) to configured group only — no extra/duplicate editions
- AI & Automation Acceptable-Use Policy: agents **must not** send external messages (Telegram posts) or publish without explicit human approval in the Approvals queue; automated schedules are pre-approved **only** for their configured destination/template

**Bottom line**: The parallel-run templates exist and weekly reviews endorse parallelisation to cut wall-clock time, but **triggering the actual runs requires the scheduler/operator** (or an approved automation) — not this agent. If you need them executed now, queue them via the scheduler or request an approval for a manual run.

## Web sources
1. [Run - Play it Online at Coolmath Games](https://www.coolmathgames.com/0-run) _(relevance 6, http)_
2. [Run 3 - Play Online at Coolmath Games](https://www.coolmathgames.com/0-run-3) _(relevance 5, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[Run 3 - Play Online for Free! | Poki](https://poki.com/en/g/run-3?msockid=210c25d2331669c40eb93dfe32f76861)~~ — thin-content (extracted text is script/config, not prose)

## Vault hits at time of research
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilrrn1.md]] (line 3)
- [[0-Inbox/202612110625-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[0-Inbox/202612110626-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-06.md]] (line 15)
- [[_naxion/weekly-improvements/2026-11-29.md]] (line 15)
- [[_naxion/pigeon-reports/2026-11-20.md]] (line 5)
