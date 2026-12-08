---
type: job
title: Africa Tech Alerts — BREAKING (threats & breakthroughs)
slug: africa-tech-alerts-breaking-threats-breakthroughs--f622394d
created: 2026-12-07T12:32:09.721Z
jobId: f622394d-849d-44f7-872f-0a6f4d572adc
status: failed
template: africa-tech-alerts
persona: naxie
personaName: Naxie
startedAt: 2026-12-07T11:28:51.671Z
finishedAt: 2026-12-07T12:32:09.721Z
---

# Africa Tech Alerts — BREAKING (threats & breakthroughs)

- **Status:** failed
- **Template:** africa-tech-alerts
- **Started:** 2026-12-07T11:28:51.671Z
- **Finished:** 2026-12-07T12:32:09.721Z
- **Title:** Africa Tech Alerts — BREAKING (threats & breakthroughs)

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep threats + breakthroughs — `pipeline` (8.4s)
2. ✓ Dedupe + enrich — `pipeline` (8.6s)
3. ✓ Quality rank — `pipeline` (3797.4s)
4. · Build alerts card — `pipeline`
5. · Post to Telegram — `pipeline`

## Error
```
Timed out after 45 min (watchdog)
```

<details><summary>Log</summary>

```
[2026-12-07T11:28:52.112Z] Started after 0s in the task queue.
[2026-12-07T11:28:52.217Z] Sweeping for dangerous or amazing tech in, around and to Africa.
[2026-12-07T11:28:52.217Z] [alerts] quality pipeline: RSS (≤48h) + threat/breakthrough search → dedupe → enrich → quality rank
[2026-12-07T11:28:59.866Z] [alerts] web search gathered 14 candidates (quality-filtered).
[2026-12-07T11:29:00.645Z] [rss/africa] curated feeds: 8 fresh items (≤48h).
[2026-12-07T11:29:00.803Z] [history] 229 URLs posted in last 7d
[2026-12-07T11:29:00.803Z] [history] skip already-posted daily.dev
[2026-12-07T11:29:00.803Z] [history] skip already-posted iafrica.com
[2026-12-07T11:29:00.848Z] [filter] deduped 22 → 20 (spam/history removed)
[2026-12-07T11:29:02.099Z] [enrich] daily.dev 150 → 1051 chars
[2026-12-07T11:29:02.582Z] [enrich] iafrica.com 121 → 1022 chars
[2026-12-07T12:32:06.134Z] [enrich] daily.dev 138 → 1039 chars
[2026-12-07T12:32:06.535Z] [enrich] iafrica.com 106 → 1007 chars
[2026-12-07T12:32:07.451Z] [enrich] daily.dev 133 → 1034 chars
[2026-12-07T12:32:08.888Z] [enrich] daily.dev 147 → 1048 chars
[2026-12-07T12:32:09.604Z] [quality] scoring skipped: aborted before acquiring local LLM slot — keeping authority-sorted order
[2026-12-07T12:32:09.606Z] Picked 12 fresh candidates (top score 7) — drafting the daily card.
```
</details>
