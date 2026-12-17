---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-e66189a0
created: 2026-12-16T06:23:23.732Z
jobId: e66189a0-02d1-4302-b491-5fdb75595b1a
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-16T06:07:52.254Z
finishedAt: 2026-12-16T06:23:23.731Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-16T06:07:52.254Z
- **Finished:** 2026-12-16T06:23:23.731Z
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
1. ✓ Sweep event sources — `pipeline` (69.1s)
2. ✓ Dedupe + enrich — `pipeline` (69.6s)
3. ✓ Build events table — `pipeline` (166.4s)
4. ✓ Post to Telegram — `pipeline` (167.2s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-16

⭐ TOP PICK: Fireworks Ultra-fast Buildathon — 7-day global buildathon with $100K prize pool, live now until Dec 21 | TBA

📅 EVENTS & COMPETITION SCAN — 2026-12-16
Fireworks Ultra-fast Buildathon — 7-day global buildathon with $100K prize pool, live now until Dec 21 | TBA

🌍 Fireworks Ultra-fast Buildathon
📅 Dec 15–21 (5 days left) | 📍 Remote | Free
🏆 $100K in prizes | ⏰ TBA
👥 Who: developers, builders | 🔗 TBA
💡 Why attend: Win share of $100K prize pool in 7-day global buildathon

1 free · 0 paid · 1 remote global
Fireworks Ultra-fast Buildathon | 2026-12-15 | TBA

1 free · 0 paid · 1 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-16T06:07:52.254Z] Queued — 0 tasks ahead (cap 2 running at once).
[2026-12-16T06:20:36.515Z] Started after 764s in the task queue.
[2026-12-16T06:20:36.524Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-16T06:20:36.525Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-16T06:20:43.258Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-16T06:21:45.632Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-16T06:21:46.062Z] [history] 253 URLs posted in last 7d
[2026-12-16T06:21:46.065Z] [history] skip already-posted newzimbabwe.com
[2026-12-16T06:21:46.079Z] [filter] deduped 22 → 21 (spam/history removed)
[2026-12-16T06:21:46.451Z] [enrich] simonwillison.net 125 → 1026 chars
[2026-12-16T06:21:46.542Z] [enrich] simonwillison.net 67 → 968 chars
[2026-12-16T06:21:46.570Z] [enrich] simonwillison.net 46 → 947 chars
[2026-12-16T06:21:46.680Z] [enrich] theverge.com 67 → 968 chars
[2026-12-16T06:21:46.816Z] [enrich] techcrunch.com 103 → 1004 chars
[2026-12-16T06:21:46.819Z] [enrich] techcrunch.com 109 → 1010 chars
[2026-12-16T06:21:46.827Z] [enrich] techcrunch.com 90 → 991 chars
[2026-12-16T06:21:57.075Z] [enrich] arstechnica.com 95 → 255 chars
[2026-12-16T06:21:57.075Z] Formatting 20 event candidates into the scan table.
[2026-12-16T06:23:22.961Z] [tracker] no machine-readable deadlines this run
[2026-12-16T06:23:22.964Z] [metrics] events candidates=20 picked=https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/ score=? domains=simonwillison.net,techcrunch.com,techcrunch.com,arstechnica.com,techcrunch.com,theverge.com,simonwillison.net,simonwillison.net
[2026-12-16T06:23:23.731Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
