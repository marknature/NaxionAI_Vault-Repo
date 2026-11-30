---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-1a118657
created: 2026-11-30T06:20:17.055Z
jobId: 1a118657-0831-446d-a022-149e364b527c
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-11-30T06:11:11.013Z
finishedAt: 2026-11-30T06:20:17.055Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-11-30T06:11:11.013Z
- **Finished:** 2026-11-30T06:20:17.055Z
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
1. ✓ Sweep event sources — `pipeline` (4.3s)
2. ✓ Dedupe + enrich — `pipeline` (4.3s)
3. ✓ Build events table — `pipeline` (53.8s)
4. ✓ Post to Telegram — `pipeline` (54.5s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-11-30

⭐ TOP PICK: None — No qualifying future events in provided candidates; all listed events (DevFest Harare Oct 24, Pre DevFest Oct 23, Build with AI Aug 1, DevFest 2025 Oct 25, UC Berkeley AI Hackathon 2025) occurred before today 2026-11-30 | N/A

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-11-30T06:11:11.014Z] Queued — 1 task ahead (cap 2 running at once).
[2026-11-30T06:19:22.535Z] Started after 492s in the task queue.
[2026-11-30T06:19:22.539Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-11-30T06:19:22.539Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-11-30T06:19:23.924Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-30T06:19:26.817Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-11-30T06:19:26.867Z] [history] 207 URLs posted in last 7d
[2026-11-30T06:19:26.867Z] [history] skip already-posted devpost.com
[2026-11-30T06:19:26.867Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-11-30T06:19:26.867Z] [history] skip already-posted buildwithai.devpost.com
[2026-11-30T06:19:26.867Z] [history] skip already-posted lablab.ai
[2026-11-30T06:19:26.872Z] [filter] deduped 22 → 18 (spam/history removed)
[2026-11-30T06:19:26.875Z] [enrich] simonwillison.net 99 → 1000 chars
[2026-11-30T06:19:26.875Z] [enrich] techcrunch.com 114 → 1015 chars
[2026-11-30T06:19:27.021Z] [enrich] simonwillison.net 48 → 949 chars
[2026-11-30T06:19:27.064Z] [enrich] theverge.com 86 → 987 chars
[2026-11-30T06:19:27.065Z] [enrich] theverge.com 84 → 985 chars
[2026-11-30T06:19:27.095Z] [enrich] techcrunch.com 96 → 997 chars
[2026-11-30T06:19:27.167Z] [enrich] theverge.com 73 → 974 chars
[2026-11-30T06:19:27.437Z] [enrich] ventureburn.com 97 → 796 chars
[2026-11-30T06:19:27.438Z] Formatting 18 event candidates into the scan table.
[2026-11-30T06:20:16.293Z] [tracker] no machine-readable deadlines this run
[2026-11-30T06:20:16.297Z] [metrics] events candidates=18 picked=https://techcrunch.com/2026/11/29/from-smart-contact-lenses-to-smart-bandages-tech-is-getting-closer-to-the-human-body/ score=? domains=techcrunch.com,simonwillison.net,ventureburn.com,techcrunch.com,theverge.com,theverge.com,theverge.com,simonwillison.net
[2026-11-30T06:20:17.055Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
