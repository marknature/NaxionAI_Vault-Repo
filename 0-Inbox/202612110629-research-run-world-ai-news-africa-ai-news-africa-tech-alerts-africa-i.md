---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-11
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

I cannot execute pipeline runs — I'm a research synthesiser, not the scheduler/orchestrator. The vault contains multiple templates and research notes for running these four news pipelines in parallel (e.g., `_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md` and several inbox entries from Dec 11 and Nov 30) [vault:_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3], [vault:0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2], [vault:0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2].

**What the evidence shows:**
- Templates exist for a custom parallel run of `world-ai-news`, `africa-ai-news`, `africa-tech-alerts`, and `africa-intelligence-brief`.
- Reflections note pipeline latency is highly variable (avg ~122s, with outliers >800s) and suggest parallelizing the Africa-focused news pipelines since they share upstream sources [vault:_naxion/weekly-improvements/2026-12-06.md:15].

**To actually run them:** trigger the custom template via the scheduler/orchestration API (e.g., `POST /api/tasks/run` with the template ID) or queue the four templates concurrently. The news-editorial-standards policy governs their output (scheduled times, quality gates, no duplicate posts within 7 days).

## Web sources
1. [Run - Play it Online at Coolmath Games](https://www.coolmathgames.com/0-run) _(relevance 6, http)_
2. [Run 3 - Play Online at Coolmath Games](https://www.coolmathgames.com/0-run-3) _(relevance 5, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[Run 3 - Play Online for Free! | Poki](https://poki.com/en/g/run-3?msockid=2c50131fc3ae64bc09070b33c2996584)~~ — thin-content (extracted text is script/config, not prose)

## Vault hits at time of research
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxiltaqg.md]] (line 3)
- [[0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilrrn1.md]] (line 3)
- [[0-Inbox/202612110625-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[0-Inbox/202612110626-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-06.md]] (line 15)
