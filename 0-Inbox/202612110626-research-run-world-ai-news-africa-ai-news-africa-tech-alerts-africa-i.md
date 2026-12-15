---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-11
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

Based on the vault evidence, running these four news pipelines in parallel has been researched but faces significant operational constraints:

**Current State (from weekly reflections):**
- **africa-ai-news** has failed with 530s runtime (2026-11-29) and shows high latency variability [vault:_naxion/weekly-improvements/2026-11-29.md:15]
- **Pipeline steps dominate runtime** — 24 runs/day at 47-86s each, with some jobs exceeding 100s [vault:_naxion/weekly-improvements/2026-11-29.md:15]
- **Critical silent failures**: `peer.review` tool fails 100% (3/3 runs), `evening-recap` produces zero output on multiple days, and 3 `insights:general-task` tasks stall [vault:_naxion/weekly-improvements/2026-12-06.md:15]

**Governance Constraints:**
- The **ai-automation-acceptable-use policy** prohibits agents from publishing/posting content to external channels (Telegram groups, etc.) without explicit human approval recorded in the Approvals queue. Automated schedules are pre-approved only for their *configured destination and template* — I cannot trigger ad-hoc runs.
- The **news-editorial-standards policy** requires daily editions to post once at scheduled times (Africa 08:00, World 09:00, SI 09:30) with fixed headers and quality gates. Manual runs obey the breaking-news threshold; they don't bypass editorial standards.

**Recommendation from reflections:**
- Consider **splitting the 150s+ pipeline jobs** (world-ai-news, weekend-digest) into parallel sub-pipelines or caching research results to cut wall time [vault:_naxion/reflections/2026-12-05.md]
- **Profile pipeline internals** on slow jobs (e.g., 58c4f127 with 3 steps >130s) to identify bottleneck stages [vault:_naxion/reflections/2026-11-28.md]

**Bottom line:** The research note exists [vault:0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2], but parallel execution would require scheduler changes, bottleneck fixes (especially `peer.review`), and adherence to the pre-approved schedule/destination rules. I cannot trigger these runs — only the scheduler or an approved operator action can.

## Web sources
1. [Run - Play it Online at Coolmath Games](https://www.coolmathgames.com/0-run) _(relevance 6, http)_
2. [Run 3 - Play Online at Coolmath Games](https://www.coolmathgames.com/0-run-3) _(relevance 5, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[Run 3 - Play Online for Free! | Poki](https://poki.com/en/g/run-3?msockid=2dfef5b665b164331b4ded9a648365d7)~~ — thin-content (extracted text is script/config, not prose)

## Vault hits at time of research
- [[0-Inbox/202611300743-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-06.md]] (line 15)
- [[_naxion/weekly-improvements/2026-11-29.md]] (line 15)
- [[_naxion/pigeon-reports/2026-11-20.md]] (line 5)
