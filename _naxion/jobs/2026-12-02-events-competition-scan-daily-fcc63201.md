---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-fcc63201
created: 2026-12-02T06:10:43.498Z
jobId: fcc63201-6fab-427f-8eef-5f08335c84c0
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-02T05:57:10.063Z
finishedAt: 2026-12-02T06:10:43.498Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-02T05:57:10.063Z
- **Finished:** 2026-12-02T06:10:43.498Z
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
1. ✓ Sweep event sources — `pipeline` (6.6s)
2. ✓ Dedupe + enrich — `pipeline` (6.6s)
3. ✓ Build events table — `pipeline` (812.6s)
4. ✓ Post to Telegram — `pipeline` (813.4s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-02

⭐ TOP PICK: GDG Harare presents DevFest Harare: Building in the Agentic Era — a unique opportunity to learn and network with fellow tech enthusiasts and industry leaders (registration deadline) | https://gdg.community.dev/events/details/google-gdg-harare-presents-devfest-harare-building-in-the-agentic-era/

📅 Oct 24, 2026 | 📍 15015 Ganges Road, Harare, Oct 24, 9:00 AM – 5:00 PM | Free | https://gdg.community.dev/events/details/google-gdg-harare-presents-devfest-harare-building-in-the-agentic-era/

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-02T05:57:10.116Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-02T05:57:10.120Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-02T05:57:15.464Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-02T05:57:16.707Z] [events] web search gathered 18 candidates (quality-filtered).
[2026-12-02T05:57:16.751Z] [history] 211 URLs posted in last 7d
[2026-12-02T05:57:16.752Z] [history] skip already-posted devpost.com
[2026-12-02T05:57:16.752Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-12-02T05:57:16.752Z] [history] skip already-posted learn-ai-basics.devpost.com
[2026-12-02T05:57:16.752Z] [history] skip already-posted lablab.ai
[2026-12-02T05:57:16.752Z] [history] skip already-posted sessionize.com
[2026-12-02T05:57:16.761Z] [filter] deduped 26 → 21 (spam/history removed)
[2026-12-02T05:57:17.051Z] [enrich] simonwillison.net 85 → 986 chars
[2026-12-02T05:57:17.542Z] [enrich] blogs.nvidia.com 130 → 1031 chars
[2026-12-02T05:57:17.562Z] [enrich] techcrunch.com 82 → 983 chars
[2026-12-02T05:57:17.593Z] [enrich] ventureburn.com 94 → 823 chars
[2026-12-02T05:57:17.616Z] [enrich] techcrunch.com 75 → 976 chars
[2026-12-02T05:57:17.681Z] [enrich] ventureburn.com 93 → 815 chars
[2026-12-02T05:57:17.878Z] [enrich] simonwillison.net 46 → 947 chars
[2026-12-02T05:57:28.054Z] [enrich] blogs.nvidia.com 105 → 1006 chars
[2026-12-02T05:57:28.054Z] Formatting 20 event candidates into the scan table.
[2026-12-02T06:10:42.725Z] [tracker] 7 deadlines tracked
[2026-12-02T06:10:42.730Z] [metrics] events candidates=20 picked=https://gdg.community.dev/events/details/google-gdg-harare-presents-devfest-harare-building-in-the-agentic-era/ score=? domains=blogs.nvidia.com,blogs.nvidia.com,ventureburn.com,ventureburn.com,simonwillison.net,techcrunch.com,techcrunch.com,simonwillison.net
[2026-12-02T06:10:43.497Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
