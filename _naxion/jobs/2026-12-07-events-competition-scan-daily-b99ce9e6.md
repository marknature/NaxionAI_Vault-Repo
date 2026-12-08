---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-b99ce9e6
created: 2026-12-07T06:04:10.061Z
jobId: b99ce9e6-b762-4c25-a2d1-7fc7905219ef
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-07T05:52:03.720Z
finishedAt: 2026-12-07T06:04:10.061Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-07T05:52:03.720Z
- **Finished:** 2026-12-07T06:04:10.061Z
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
1. ✓ Sweep event sources — `pipeline` (6.7s)
2. ✓ Dedupe + enrich — `pipeline` (6.8s)
3. ✓ Build events table — `pipeline` (725.5s)
4. ✓ Post to Telegram — `pipeline` (726.3s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-07

⭐ TOP PICK: **UC Berkeley AI Hackathon 2026** — Come join us at the world's largest AI hackathon (registration deadline) | [UC Berkeley AI Hackathon 2026](https://ai-hackathon-2026.devpost.com/)

**💻 Hackathon/Coding Challenge**

8 free · 2 paid · 2 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-07T05:52:03.778Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-07T05:52:03.778Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-07T05:52:08.254Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-07T05:52:10.494Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-07T05:52:10.593Z] [history] 227 URLs posted in last 7d
[2026-12-07T05:52:10.595Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-12-07T05:52:10.595Z] [history] skip already-posted learn-ai-basics.devpost.com
[2026-12-07T05:52:10.595Z] [history] skip already-posted lablab.ai
[2026-12-07T05:52:10.595Z] [history] skip already-posted gdg.community.dev
[2026-12-07T05:52:10.595Z] [history] skip already-posted sessionize.com
[2026-12-07T05:52:10.613Z] [filter] deduped 22 → 17 (spam/history removed)
[2026-12-07T05:52:11.055Z] [enrich] simonwillison.net 128 → 1029 chars
[2026-12-07T05:52:11.122Z] [enrich] simonwillison.net 63 → 964 chars
[2026-12-07T05:52:11.278Z] [enrich] theverge.com 102 → 1003 chars
[2026-12-07T05:52:11.313Z] [enrich] techcrunch.com 100 → 1001 chars
[2026-12-07T05:52:11.321Z] [enrich] theverge.com 65 → 966 chars
[2026-12-07T05:52:11.327Z] [enrich] theverge.com 69 → 970 chars
[2026-12-07T05:52:11.329Z] [enrich] techcrunch.com 125 → 1026 chars
[2026-12-07T05:52:11.331Z] [enrich] techcrunch.com 100 → 1001 chars
[2026-12-07T05:52:11.331Z] Formatting 17 event candidates into the scan table.
[2026-12-07T06:04:09.291Z] [tracker] 3 deadlines tracked
[2026-12-07T06:04:09.349Z] [metrics] events candidates=17 picked=https://ai-hackathon-2026.devpost.com/ score=? domains=simonwillison.net,techcrunch.com,theverge.com,techcrunch.com,techcrunch.com,theverge.com,theverge.com,simonwillison.net
[2026-12-07T06:04:10.061Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
