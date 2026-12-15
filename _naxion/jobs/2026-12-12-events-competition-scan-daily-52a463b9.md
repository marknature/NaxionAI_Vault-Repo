---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-52a463b9
created: 2026-12-12T05:31:15.900Z
jobId: 52a463b9-aeee-49a3-909a-57900374dd98
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-12T05:30:12.856Z
finishedAt: 2026-12-12T05:31:15.900Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-12T05:30:12.856Z
- **Finished:** 2026-12-12T05:31:15.900Z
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
1. ✓ Sweep event sources — `pipeline` (21.7s)
2. ✓ Dedupe + enrich — `pipeline` (21.7s)
3. ✓ Build events table — `pipeline` (62.3s)
4. ✓ Post to Telegram — `pipeline` (63.0s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-12

⭐ TOP PICK: None — no qualifying event candidates in provided list | N/A

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-12T05:30:12.881Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-12T05:30:12.881Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-12T05:30:21.143Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-12T05:30:34.558Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-12T05:30:34.598Z] [history] 241 URLs posted in last 7d
[2026-12-12T05:30:34.601Z] [filter] deduped 22 → 21 (spam/history removed)
[2026-12-12T05:30:34.765Z] [enrich] theverge.com 84 → 985 chars
[2026-12-12T05:30:34.809Z] [enrich] techcrunch.com 96 → 997 chars
[2026-12-12T05:30:35.604Z] [enrich] instructables.com 164 → 1065 chars
[2026-12-12T05:30:35.672Z] [enrich] simonwillison.net 126 → 1027 chars
[2026-12-12T05:30:35.767Z] [enrich] techinafrica.com 134 → 587 chars
[2026-12-12T05:30:39.075Z] [enrich] techinafrica.com 133 → 1034 chars
[2026-12-12T05:30:39.446Z] [enrich] techinafrica.com 124 → 1025 chars
[2026-12-12T05:30:42.397Z] [enrich] arstechnica.com 101 → 1002 chars
[2026-12-12T05:30:42.397Z] Formatting 20 event candidates into the scan table.
[2026-12-12T05:31:15.219Z] [tracker] no machine-readable deadlines this run
[2026-12-12T05:31:15.220Z] [metrics] events candidates=20 picked=https://www.techinafrica.com/african-technology-innovation-is-ahead-of-global-investor-expectations-says-veteran-technology-investor/ score=? domains=techinafrica.com,techinafrica.com,simonwillison.net,techinafrica.com,arstechnica.com,techcrunch.com,theverge.com,instructables.com
[2026-12-12T05:31:15.899Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
