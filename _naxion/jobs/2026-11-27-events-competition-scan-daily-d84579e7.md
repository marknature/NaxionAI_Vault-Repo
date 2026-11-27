---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-d84579e7
created: 2026-11-27T05:32:50.104Z
jobId: d84579e7-28f8-43c5-b20d-cc4100300e94
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-11-27T05:30:24.948Z
finishedAt: 2026-11-27T05:32:50.104Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-11-27T05:30:24.948Z
- **Finished:** 2026-11-27T05:32:50.104Z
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
1. ✓ Sweep event sources — `pipeline` (6.2s)
2. ✓ Dedupe + enrich — `pipeline` (6.2s)
3. ✓ Build events table — `pipeline` (144.2s)
4. ✓ Post to Telegram — `pipeline` (145.1s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-11-27

⭐ TOP PICK: Starfield Labs AI Hackathons — Cash prizes for building AI agents/LLM apps on free open platform with rolling online hackathons | https://lablab.ai/apps

📅 EVENTS & COMPETITION SCAN — 2026-11-27
Starfield Labs AI Hackathons — Cash prizes for building AI agents/LLM apps on free open platform with rolling online hackathons | https://lablab.ai/apps

🌍 Build with AI - Google Developer Groups GGITS
📅 TBA | 📍 Remote (Devpost) | Free
🏆 TBA | ⏰ TBA
👥 Who: developers, designers, creators | 🔗 https://buildwithai.devpost.com/
💡 Why attend: Leverage AI/ML to build innovative solutions alongside global developer community on Google-backed platform

🌍 Starfield Labs AI Hackathons
📅 TBA | 📍 Online & In-person | Free
🏆 Cash prizes | ⏰ TBA
👥 Who: All levels (developers, builders) | 🔗 https://lablab.ai/apps
💡 Why attend: Build AI agents and LLM apps for cash prizes on a free, open platform with solo/team options

2 free · 0 paid · 2 remote global

2 free · 0 paid · 2 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-11-27T05:30:24.960Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-11-27T05:30:24.960Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-11-27T05:30:29.353Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-27T05:30:31.112Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-11-27T05:30:31.148Z] [history] 194 URLs posted in last 7d
[2026-11-27T05:30:31.149Z] [history] skip already-posted devpost.com
[2026-11-27T05:30:31.149Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-11-27T05:30:31.149Z] [history] skip already-posted sessionize.com
[2026-11-27T05:30:31.152Z] [filter] deduped 22 → 19 (spam/history removed)
[2026-11-27T05:30:31.531Z] [enrich] arxiv.org 119 → 1020 chars
[2026-11-27T05:30:31.534Z] [enrich] arxiv.org 97 → 998 chars
[2026-11-27T05:30:31.535Z] [enrich] arxiv.org 148 → 1049 chars
[2026-11-27T05:30:37.675Z] [enrich] arxiv.org 86 → 987 chars
[2026-11-27T05:30:37.676Z] [enrich] arxiv.org 97 → 998 chars
[2026-11-27T05:30:37.677Z] [enrich] arxiv.org 102 → 1003 chars
[2026-11-27T05:30:37.678Z] [enrich] arxiv.org 72 → 973 chars
[2026-11-27T05:30:37.678Z] [enrich] arxiv.org 115 → 1016 chars
[2026-11-27T05:30:37.678Z] Formatting 19 event candidates into the scan table.
[2026-11-27T05:32:49.200Z] [tracker] 8 deadlines tracked
[2026-11-27T05:32:49.204Z] [metrics] events candidates=19 picked=https://lablab.ai/apps score=? domains=arxiv.org,arxiv.org,arxiv.org,arxiv.org,arxiv.org,arxiv.org,arxiv.org,arxiv.org
[2026-11-27T05:32:50.103Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
