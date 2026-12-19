---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-3b350566
created: 2026-12-19T05:34:45.359Z
jobId: 3b350566-2197-4874-8264-63987f9b8ebc
status: failed
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-19T05:30:02.674Z
finishedAt: 2026-12-19T05:34:45.359Z
---

# Events & Competition Scan — daily

- **Status:** failed
- **Template:** events-competition-scan
- **Started:** 2026-12-19T05:30:02.674Z
- **Finished:** 2026-12-19T05:34:45.359Z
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
1. ✓ Sweep event sources — `pipeline` (6.2s)
2. ✓ Dedupe + enrich — `pipeline` (6.3s)
3. · Build events table — `pipeline`
4. · Post to Telegram — `pipeline`

## Error
```
terminated
```

<details><summary>Log</summary>

```
[2026-12-19T05:30:02.686Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-19T05:30:02.687Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-19T05:30:08.851Z] [events] web search gathered 15 candidates (quality-filtered).
[2026-12-19T05:30:08.926Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-19T05:30:08.984Z] [history] 260 URLs posted in last 7d
[2026-12-19T05:30:08.985Z] [history] skip already-posted lablab.ai
[2026-12-19T05:30:08.985Z] [history] skip already-posted gdg.community.dev
[2026-12-19T05:30:08.988Z] [filter] deduped 23 → 21 (spam/history removed)
[2026-12-19T05:30:09.061Z] [enrich] techcrunch.com 103 → 1004 chars
[2026-12-19T05:30:09.070Z] [enrich] theverge.com 100 → 1001 chars
[2026-12-19T05:30:09.135Z] [enrich] techcrunch.com 121 → 1022 chars
[2026-12-19T05:30:09.170Z] [enrich] theverge.com 74 → 975 chars
[2026-12-19T05:30:09.171Z] [enrich] theverge.com 89 → 990 chars
[2026-12-19T05:30:18.893Z] [enrich] arstechnica.com 103 → 197 chars
[2026-12-19T05:30:19.244Z] [enrich] arstechnica.com 93 → 213 chars
[2026-12-19T05:30:19.661Z] [enrich] arstechnica.com 88 → 203 chars
[2026-12-19T05:30:19.661Z] Formatting 20 event candidates into the scan table.
[2026-12-19T05:34:45.359Z] error: terminated
```
</details>
