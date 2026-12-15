---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-79718fdd
created: 2026-12-09T06:29:08.634Z
jobId: 79718fdd-93e1-4d94-8cf5-bdb21b528feb
status: failed
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-09T05:35:22.461Z
finishedAt: 2026-12-09T06:29:08.602Z
---

# Events & Competition Scan — daily

- **Status:** failed
- **Template:** events-competition-scan
- **Started:** 2026-12-09T05:35:22.461Z
- **Finished:** 2026-12-09T06:29:08.602Z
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
1. ✓ Sweep event sources — `pipeline` (3209.9s)
2. ✓ Dedupe + enrich — `pipeline` (3210.1s)
3. · Build events table — `pipeline`
4. · Post to Telegram — `pipeline`

## Error
```
Timed out after 45 min (watchdog)
```

<details><summary>Log</summary>

```
[2026-12-09T05:35:22.724Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-09T05:35:22.724Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-09T06:28:52.580Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-09T06:28:52.815Z] [history] 235 URLs posted in last 7d
[2026-12-09T06:28:52.816Z] [history] skip already-posted gdg.community.dev
[2026-12-09T06:28:52.820Z] [filter] deduped 14 → 13 (spam/history removed)
[2026-12-09T06:28:57.368Z] [enrich] gdg.community.dev 149 → 1050 chars
[2026-12-09T06:28:57.746Z] [enrich] gdg.community.dev 153 → 1054 chars
[2026-12-09T06:28:58.479Z] [enrich] gdg.community.dev 161 → 1062 chars
[2026-12-09T06:28:59.158Z] [enrich] gdg.community.dev 162 → 1063 chars
[2026-12-09T06:28:59.590Z] [enrich] whatsapp.com 138 → 1039 chars
[2026-12-09T06:29:03.226Z] [enrich] dev.events 159 → 1060 chars
[2026-12-09T06:29:04.814Z] [enrich] meetup.com 162 → 1063 chars
[2026-12-09T06:29:08.217Z] [enrich] meetup.com 163 → 1064 chars
[2026-12-09T06:29:08.217Z] Formatting 13 event candidates into the scan table.
```
</details>
