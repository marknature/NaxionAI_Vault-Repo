---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-8d65dd6b
created: 2026-12-05T05:31:17.344Z
jobId: 8d65dd6b-d124-4e5a-b812-5a3e8f51c97f
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-05T05:30:15.183Z
finishedAt: 2026-12-05T05:31:17.333Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-05T05:30:15.183Z
- **Finished:** 2026-12-05T05:31:17.333Z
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
1. ✓ Sweep event sources — `pipeline` (9.5s)
2. ✓ Dedupe + enrich — `pipeline` (9.7s)
3. ✓ Build events table — `pipeline` (61.4s)
4. ✓ Post to Telegram — `pipeline` (62.1s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-05

⭐ TOP PICK: No qualifying future events found in candidate data — all listed events are past (DevFest Oct 2025) or lack usable details (dates, prizes, deadlines) |

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-05T05:30:15.207Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-05T05:30:15.207Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-05T05:30:21.668Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-05T05:30:24.734Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-05T05:30:24.935Z] [history] 220 URLs posted in last 7d
[2026-12-05T05:30:24.936Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-12-05T05:30:24.936Z] [history] skip already-posted learn-ai-basics.devpost.com
[2026-12-05T05:30:24.936Z] [history] skip already-posted lablab.ai
[2026-12-05T05:30:24.936Z] [history] skip already-posted gdg.community.dev
[2026-12-05T05:30:24.939Z] [filter] deduped 22 → 18 (spam/history removed)
[2026-12-05T05:30:25.081Z] [enrich] theverge.com 113 → 1014 chars
[2026-12-05T05:30:25.098Z] [enrich] theverge.com 55 → 956 chars
[2026-12-05T05:30:25.113Z] [enrich] theverge.com 77 → 978 chars
[2026-12-05T05:30:25.338Z] [enrich] techcrunch.com 101 → 1002 chars
[2026-12-05T05:30:25.685Z] [enrich] simonwillison.net 100 → 1001 chars
[2026-12-05T05:30:25.954Z] [enrich] simonwillison.net 81 → 982 chars
[2026-12-05T05:30:26.792Z] [enrich] techcrunch.com 82 → 983 chars
[2026-12-05T05:30:36.452Z] [enrich] arstechnica.com 113 → 1014 chars
[2026-12-05T05:30:36.452Z] Formatting 18 event candidates into the scan table.
[2026-12-05T05:31:16.575Z] [tracker] no machine-readable deadlines this run
[2026-12-05T05:31:16.578Z] [metrics] events candidates=18 picked=https://www.theverge.com/tech/1050757/chamberlain-garage-door-smart-home-camera-tos-terms-service-train-ai-license score=? domains=theverge.com,arstechnica.com,techcrunch.com,simonwillison.net,techcrunch.com,simonwillison.net,theverge.com,theverge.com
[2026-12-05T05:31:17.333Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
