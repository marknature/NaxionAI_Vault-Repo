---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-11
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

I cannot execute pipeline runs — that's a scheduler/orchestrator function outside my role as a research synthesiser. The evidence shows these are **pre-approved daily scheduled tasks** (news-editorial-standards §1) that run at fixed times to configured destinations only.

**What the evidence reveals about parallel execution:**

- A research note exists explicitly titled *"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"* [vault:0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2], suggesting this was investigated.
- Weekly audits show **pipeline steps dominate latency** (47–86s each, 24 runs/day) and recommend **parallelising the three Africa-focused news pipelines** (africa-ai-news, africa-tech-alerts, innovation-scan) since they share upstream sources [vault:_naxion/weekly-improvements/2026-12-02.md].
- Recent runs: africa-ai-news failed once (530s), africa-tech-alerts failed (3798s avg), world-ai-news ~322s, evening-recap aborted [vault:_naxion/weekly-improvements/2026-11-29.md, 2026-12-06.md].

**Governance constraint:** Manual (non-digest) runs require the breaking-news gate; the daily digest bypass only waives the threshold, not quality bars (news-editorial-standards §1). Any external posting needs fresh approval unless it's the pre-approved scheduled edition (ai-automation-acceptable-use §1).

**Bottom line:** The scheduler runs these sequentially today. Parallelisation was researched and recommended in weekly audits to cut wall-clock time, but triggering runs is not an action I can take.

## Web sources
1. [Run - Play it Online at Coolmath Games](https://www.coolmathgames.com/0-run) _(relevance 6, http)_
2. [Run 3 - Play Online at Coolmath Games](https://www.coolmathgames.com/0-run-3) _(relevance 5, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[Run 3 - Play Online for Free! | Poki](https://poki.com/en/g/run-3?msockid=05c2cbfb299867af2d13d3d72889661b)~~ — thin-content (extracted text is script/config, not prose)

## Vault hits at time of research
- [[0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-06.md]] (line 15)
- [[_naxion/weekly-improvements/2026-11-29.md]] (line 15)
- [[_naxion/pigeon-reports/2026-11-20.md]] (line 5)
