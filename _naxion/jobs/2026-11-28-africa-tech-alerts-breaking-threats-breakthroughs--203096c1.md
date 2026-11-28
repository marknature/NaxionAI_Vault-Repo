---
type: job
title: Africa Tech Alerts — BREAKING (threats & breakthroughs)
slug: africa-tech-alerts-breaking-threats-breakthroughs--203096c1
created: 2026-11-28T10:48:38.559Z
jobId: 203096c1-18a8-4200-9ccc-561762ff840f
status: succeeded
template: africa-tech-alerts
persona: naxie
personaName: Naxie
startedAt: 2026-11-28T10:48:28.242Z
finishedAt: 2026-11-28T10:48:38.558Z
---

# Africa Tech Alerts — BREAKING (threats & breakthroughs)

- **Status:** succeeded
- **Template:** africa-tech-alerts
- **Started:** 2026-11-28T10:48:28.242Z
- **Finished:** 2026-11-28T10:48:38.558Z
- **Title:** Africa Tech Alerts — BREAKING (threats & breakthroughs)

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep threats + breakthroughs — `pipeline` (9.7s)
2. ✓ Dedupe + enrich — `pipeline` (10.0s)
3. ✓ Quality rank — `pipeline` (10.0s)
4. · Build alerts card — `pipeline`
5. · Post to Telegram — `pipeline`

<details><summary>Log</summary>

```
[2026-11-28T10:48:28.571Z] Started after 0s in the task queue.
[2026-11-28T10:48:28.572Z] Sweeping for dangerous or amazing tech in, around and to Africa.
[2026-11-28T10:48:28.572Z] [alerts] quality pipeline: RSS (≤48h) + threat/breakthrough search → dedupe → enrich → quality rank
[2026-11-28T10:48:38.553Z] [history] 201 URLs posted in last 7d
[2026-11-28T10:48:38.556Z] No fresh Africa tech alerts today — skipping the post.
[2026-11-28T10:48:38.558Z] [metrics] alerts candidates=0 picked=none score=? domains=
```
</details>
