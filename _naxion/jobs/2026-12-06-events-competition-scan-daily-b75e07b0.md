---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-b75e07b0
created: 2026-12-06T05:31:10.002Z
jobId: b75e07b0-8cba-4b90-9112-41754ef6b74c
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-06T05:30:20.471Z
finishedAt: 2026-12-06T05:31:09.991Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-06T05:30:20.471Z
- **Finished:** 2026-12-06T05:31:09.991Z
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
1. ✓ Sweep event sources — `pipeline` (10.0s)
2. ✓ Dedupe + enrich — `pipeline` (10.2s)
3. ✓ Build events table — `pipeline` (48.8s)
4. ✓ Post to Telegram — `pipeline` (49.5s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-06

⭐ TOP PICK: None — no qualifying upcoming events found in candidates |

💻 No qualifying events

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-06T05:30:20.482Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-06T05:30:20.483Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-06T05:30:28.697Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-06T05:30:30.502Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-06T05:30:30.662Z] [history] 223 URLs posted in last 7d
[2026-12-06T05:30:30.663Z] [history] skip already-posted learn-ai-basics.devpost.com
[2026-12-06T05:30:30.663Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-12-06T05:30:30.663Z] [history] skip already-posted lablab.ai
[2026-12-06T05:30:30.666Z] [filter] deduped 22 → 19 (spam/history removed)
[2026-12-06T05:30:30.858Z] [enrich] techcrunch.com 120 → 1021 chars
[2026-12-06T05:30:30.860Z] [enrich] theverge.com 89 → 990 chars
[2026-12-06T05:30:30.861Z] [enrich] theverge.com 73 → 974 chars
[2026-12-06T05:30:30.862Z] [enrich] theverge.com 95 → 996 chars
[2026-12-06T05:30:31.768Z] [enrich] simonwillison.net 49 → 950 chars
[2026-12-06T05:30:31.772Z] [enrich] simonwillison.net 117 → 1018 chars
[2026-12-06T05:30:35.467Z] [enrich] theverge.com 80 → 981 chars
[2026-12-06T05:30:38.979Z] [enrich] arstechnica.com 96 → 997 chars
[2026-12-06T05:30:38.979Z] Formatting 19 event candidates into the scan table.
[2026-12-06T05:31:09.281Z] [tracker] no machine-readable deadlines this run
[2026-12-06T05:31:09.283Z] [metrics] events candidates=19 picked=https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ score=? domains=techcrunch.com,simonwillison.net,arstechnica.com,theverge.com,theverge.com,theverge.com,theverge.com,simonwillison.net
[2026-12-06T05:31:09.990Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
