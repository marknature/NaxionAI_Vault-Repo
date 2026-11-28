---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-82f3e94c
created: 2026-11-28T05:31:37.928Z
jobId: 82f3e94c-e1b1-4b53-bcb4-d878ecf4d943
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-11-28T05:30:07.894Z
finishedAt: 2026-11-28T05:31:37.928Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-11-28T05:30:07.894Z
- **Finished:** 2026-11-28T05:31:37.928Z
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
1. ✓ Sweep event sources — `pipeline` (8.2s)
2. ✓ Dedupe + enrich — `pipeline` (8.2s)
3. ✓ Build events table — `pipeline` (89.0s)
4. ✓ Post to Telegram — `pipeline` (90.0s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-11-28

⭐ TOP PICK: Starfield Labs (lablab.ai) — gateway to live AI hackathons with sponsor prizes; new challenges drop weekly | https://lablab.ai

📅 EVENTS & COMPETITION SCAN — 2026-11-28
Starfield Labs (lablab.ai) — gateway to live AI hackathons with sponsor prizes; new challenges drop weekly | https://lablab.ai

🌍 Starfield Labs AI Hackathons (lablab.ai)
📅 TBA | 📍 Remote | Free
🏆 — | ⏰ TBA
👥 Who: developers, AI builders, students | 🔗 https://lablab.ai
💡 Why attend: single portal to browse and join live global AI hackathons with sponsor prizes — no travel, just build

🌍 Devpost Global Hackathons
📅 TBA | 📍 Remote | Free
🏆 — | ⏰ TBA
👥 Who: developers, founders, students | 🔗 https://devpost.com
💡 Why attend: discover and enter hundreds of live corporate and community hackathons with cash, credits, and hiring pipelines

2 free · 0 paid · 2 remote global

2 free · 0 paid · 2 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-11-28T05:30:07.905Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-11-28T05:30:07.905Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-11-28T05:30:12.813Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-11-28T05:30:16.077Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-28T05:30:16.112Z] [history] 199 URLs posted in last 7d
[2026-11-28T05:30:16.113Z] [history] skip already-posted devpost.com
[2026-11-28T05:30:16.113Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-11-28T05:30:16.113Z] [history] skip already-posted buildwithai.devpost.com
[2026-11-28T05:30:16.113Z] [history] skip already-posted lablab.ai
[2026-11-28T05:30:16.113Z] [history] skip already-posted sessionize.com
[2026-11-28T05:30:16.114Z] [filter] deduped 22 → 17 (spam/history removed)
[2026-11-28T05:30:16.347Z] [enrich] theverge.com 109 → 1010 chars
[2026-11-28T05:30:16.365Z] [enrich] theverge.com 96 → 997 chars
[2026-11-28T05:30:16.380Z] [enrich] theverge.com 102 → 1003 chars
[2026-11-28T05:30:16.382Z] [enrich] theverge.com 84 → 985 chars
[2026-11-28T05:30:16.419Z] [enrich] theverge.com 79 → 980 chars
[2026-11-28T05:30:16.608Z] [enrich] ventureburn.com 99 → 650 chars
[2026-11-28T05:30:16.885Z] [enrich] simonwillison.net 52 → 953 chars
[2026-11-28T05:30:22.621Z] [enrich] techinafrica.com 112 → 1013 chars
[2026-11-28T05:30:22.621Z] Formatting 17 event candidates into the scan table.
[2026-11-28T05:31:36.955Z] [tracker] 8 deadlines tracked
[2026-11-28T05:31:36.956Z] [metrics] events candidates=17 picked=https://lablab.ai score=? domains=techinafrica.com,theverge.com,theverge.com,ventureburn.com,theverge.com,theverge.com,theverge.com,simonwillison.net
[2026-11-28T05:31:37.927Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
