---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-e4e2e5d2
created: 2026-12-13T05:31:28.774Z
jobId: e4e2e5d2-db26-490d-a180-7cd5e46ae6c7
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-13T05:30:07.202Z
finishedAt: 2026-12-13T05:31:28.774Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-13T05:30:07.202Z
- **Finished:** 2026-12-13T05:31:28.774Z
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
1. ✓ Sweep event sources — `pipeline` (29.9s)
2. ✓ Dedupe + enrich — `pipeline` (30.0s)
3. ✓ Build events table — `pipeline` (80.9s)
4. ✓ Post to Telegram — `pipeline` (81.5s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-13

⭐ TOP PICK: No qualifying events found in candidates — no Zimbabwe, South Africa, pan-African or global remote hackathons with concrete dates/prizes | —

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-13T05:30:07.227Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-13T05:30:07.227Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-13T05:30:15.801Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-13T05:30:37.152Z] [events] web search gathered 18 candidates (quality-filtered).
[2026-12-13T05:30:37.215Z] [history] 245 URLs posted in last 7d
[2026-12-13T05:30:37.215Z] [history] skip already-posted britannica.com
[2026-12-13T05:30:37.215Z] [history] skip already-posted continenten.com
[2026-12-13T05:30:37.218Z] [filter] deduped 26 → 24 (spam/history removed)
[2026-12-13T05:30:37.403Z] [enrich] theverge.com 78 → 979 chars
[2026-12-13T05:30:37.448Z] [enrich] simonwillison.net 56 → 957 chars
[2026-12-13T05:30:37.450Z] [enrich] techcrunch.com 94 → 995 chars
[2026-12-13T05:30:37.453Z] [enrich] techcrunch.com 74 → 975 chars
[2026-12-13T05:30:37.466Z] [enrich] techcrunch.com 114 → 1015 chars
[2026-12-13T05:30:37.467Z] [enrich] simonwillison.net 127 → 1028 chars
[2026-12-13T05:30:37.468Z] [enrich] theverge.com 89 → 990 chars
[2026-12-13T05:30:37.542Z] [enrich] theverge.com 95 → 996 chars
[2026-12-13T05:30:37.542Z] Formatting 20 event candidates into the scan table.
[2026-12-13T05:31:28.108Z] [tracker] no machine-readable deadlines this run
[2026-12-13T05:31:28.110Z] [metrics] events candidates=20 picked=https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/ score=? domains=simonwillison.net,techcrunch.com,theverge.com,techcrunch.com,theverge.com,theverge.com,techcrunch.com,simonwillison.net
[2026-12-13T05:31:28.774Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
