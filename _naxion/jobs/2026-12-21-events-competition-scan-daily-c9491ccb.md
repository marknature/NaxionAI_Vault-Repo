---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-c9491ccb
created: 2026-12-21T06:08:22.748Z
jobId: c9491ccb-58a3-4248-bed8-f733f938cf73
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-21T06:08:03.944Z
finishedAt: 2026-12-21T06:08:22.747Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-21T06:08:03.944Z
- **Finished:** 2026-12-21T06:08:22.747Z
- **Title:** Events & Competition Scan — daily

## Inputs
```json
{
  "chatId": "8767926406",
  "ratio": "80% free, 20% paid",
  "regions": [
    "Zimbabwe",
    "South Africa",
    "Africa"
  ],
  "categories": [
    "summits",
    "conferences",
    "hackathons",
    "innovation challenges",
    "expos",
    "startup pitch",
    "corporate software competitions"
  ]
}
```

### Steps
1. ✓ Sweep event sources — `pipeline` (7.9s)
2. ✓ Dedupe + enrich — `pipeline` (8.0s)
3. · Build events table — `pipeline`
4. · Post to Telegram — `pipeline`

<details><summary>Log</summary>

```
[2026-12-21T06:08:03.945Z] Queued — 0 tasks ahead (cap 2 running at once).
[2026-12-21T06:08:14.733Z] Started after 11s in the task queue.
[2026-12-21T06:08:14.739Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-21T06:08:14.739Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-21T06:08:22.745Z] [history] 263 URLs posted in last 7d
[2026-12-21T06:08:22.746Z] No tech events or competitions found today — skipping the post.
[2026-12-21T06:08:22.747Z] [metrics] events candidates=0 picked=none score=? domains=
```
</details>
