---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-700da875
created: 2026-11-29T05:30:38.648Z
jobId: 700da875-3d89-4003-8bdb-0f06e63f13f3
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-11-29T05:30:02.516Z
finishedAt: 2026-11-29T05:30:38.637Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-11-29T05:30:02.516Z
- **Finished:** 2026-11-29T05:30:38.637Z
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
1. ✓ Sweep event sources — `pipeline` (13.3s)
2. ✓ Dedupe + enrich — `pipeline` (13.3s)
3. ✓ Build events table — `pipeline` (35.3s)
4. ✓ Post to Telegram — `pipeline` (36.1s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-11-29

⭐ TOP PICK: No qualifying upcoming events found in candidates |

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-11-29T05:30:02.527Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-11-29T05:30:02.527Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-11-29T05:30:11.650Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-11-29T05:30:15.819Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-29T05:30:15.856Z] [history] 201 URLs posted in last 7d
[2026-11-29T05:30:15.856Z] [history] skip already-posted devpost.com
[2026-11-29T05:30:15.856Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-11-29T05:30:15.856Z] [history] skip already-posted buildwithai.devpost.com
[2026-11-29T05:30:15.856Z] [history] skip already-posted lablab.ai
[2026-11-29T05:30:15.856Z] [history] skip already-posted sessionize.com
[2026-11-29T05:30:15.858Z] [filter] deduped 22 → 17 (spam/history removed)
[2026-11-29T05:30:16.143Z] [enrich] techcrunch.com 87 → 988 chars
[2026-11-29T05:30:16.180Z] [enrich] theverge.com 102 → 1003 chars
[2026-11-29T05:30:16.204Z] [enrich] theverge.com 107 → 1008 chars
[2026-11-29T05:30:16.283Z] [enrich] theverge.com 100 → 1001 chars
[2026-11-29T05:30:16.325Z] [enrich] theverge.com 67 → 968 chars
[2026-11-29T05:30:16.327Z] [enrich] theverge.com 77 → 978 chars
[2026-11-29T05:30:16.398Z] [enrich] theverge.com 80 → 981 chars
[2026-11-29T05:30:17.275Z] [enrich] ventureburn.com 86 → 772 chars
[2026-11-29T05:30:17.275Z] Formatting 17 event candidates into the scan table.
[2026-11-29T05:30:37.834Z] [tracker] no machine-readable deadlines this run
[2026-11-29T05:30:37.835Z] [metrics] events candidates=17 picked=https://www.theverge.com/tech/1045337/samsung-recompose-ai-camera score=? domains=theverge.com,theverge.com,theverge.com,techcrunch.com,ventureburn.com,theverge.com,theverge.com,theverge.com
[2026-11-29T05:30:38.637Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
