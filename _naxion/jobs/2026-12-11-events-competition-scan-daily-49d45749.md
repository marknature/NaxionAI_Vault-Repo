---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-49d45749
created: 2026-12-11T06:24:28.734Z
jobId: 49d45749-7b8b-4c10-9fe0-43746b0dd86d
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-11T06:09:07.844Z
finishedAt: 2026-12-11T06:24:28.734Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-11T06:09:07.844Z
- **Finished:** 2026-12-11T06:24:28.734Z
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
1. ✓ Sweep event sources — `pipeline` (47.6s)
2. ✓ Dedupe + enrich — `pipeline` (47.7s)
3. ✓ Build events table — `pipeline` (75.0s)
4. ✓ Post to Telegram — `pipeline` (75.7s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-11

⭐ TOP PICK: No qualifying events — candidate set contains no African tech summits, hackathons, or competitions with usable details |

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-11T06:09:07.862Z] Queued — 0 tasks ahead (cap 2 running at once).
[2026-12-11T06:23:13.051Z] Started after 845s in the task queue.
[2026-12-11T06:23:13.054Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-11T06:23:13.054Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-11T06:23:19.106Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-11T06:24:00.691Z] [events] web search gathered 17 candidates (quality-filtered).
[2026-12-11T06:24:00.732Z] [history] 238 URLs posted in last 7d
[2026-12-11T06:24:00.733Z] [history] skip already-posted britannica.com
[2026-12-11T06:24:00.733Z] [history] skip already-posted continenten.com
[2026-12-11T06:24:00.736Z] [filter] deduped 25 → 23 (spam/history removed)
[2026-12-11T06:24:00.982Z] [enrich] simonwillison.net 130 → 1031 chars
[2026-12-11T06:24:01.059Z] [enrich] theverge.com 111 → 1012 chars
[2026-12-11T06:24:02.398Z] [enrich] techcrunch.com 78 → 979 chars
[2026-12-11T06:24:03.023Z] [enrich] microsoft.com 99 → 1000 chars
[2026-12-11T06:24:03.562Z] [enrich] wired.com 119 → 1020 chars
[2026-12-11T06:24:06.975Z] [enrich] theverge.com 80 → 981 chars
[2026-12-11T06:24:07.193Z] [enrich] theverge.com 63 → 964 chars
[2026-12-11T06:24:07.290Z] [enrich] theverge.com 79 → 980 chars
[2026-12-11T06:24:07.290Z] Formatting 20 event candidates into the scan table.
[2026-12-11T06:24:28.034Z] [tracker] no machine-readable deadlines this run
[2026-12-11T06:24:28.035Z] [metrics] events candidates=20 picked=https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/ score=? domains=simonwillison.net,wired.com,theverge.com,microsoft.com,theverge.com,theverge.com,techcrunch.com,theverge.com
[2026-12-11T06:24:28.733Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
