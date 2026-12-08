---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-3cc85df5
created: 2026-12-08T06:21:05.579Z
jobId: 3cc85df5-a5ff-4dda-bd7e-f5e2ac112cd3
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-08T06:16:23.581Z
finishedAt: 2026-12-08T06:21:05.579Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-08T06:16:23.581Z
- **Finished:** 2026-12-08T06:21:05.579Z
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
1. ✓ Sweep event sources — `pipeline` (5.7s)
2. ✓ Dedupe + enrich — `pipeline` (5.8s)
3. ✓ Build events table — `pipeline` (163.2s)
4. ✓ Post to Telegram — `pipeline` (164.1s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-08

⭐ TOP PICK: LabLab Next Hackathon — Direct path to lablab.ai's 6-week NEXT accelerator for MVP-stage startups | https://lablab.ai/ai-hackathons/lablab-next-create-your-startup

📅 EVENTS & COMPETITION SCAN — 2026-12-08
LabLab Next Hackathon — Direct path to lablab.ai's 6-week NEXT accelerator for MVP-stage startups | https://lablab.ai/ai-hackathons/lablab-next-create-your-startup

🎪 TechCabal Builder's List 2025
📅 Dec 10 (2 days left) | 📍 Virtual (Pan-African) | Free
🏆 Featured profile among Africa's top 50 builders | ⏰ Dec 10 (2 days left)
👥 Who: African tech founders, builders, investors | 🔗 https://techcabal.com/2026/12/08/techcabal-daily-builders-assemble/
💡 Why attend: Get ranked on the continent's most-watched builder list for investor and peer visibility

🎪 DevFest 26 Maseru 2026
📅 TBA 2026 | 📍 Maseru, Lesotho | Free
🏆 Networking, workshops, Google developer community access | ⏰ TBA
👥 Who: Developers, students, tech enthusiasts in Southern Africa | 🔗 https://www.facebook.com/100095424703674/posts/join-us-for-an-exciting-day-of-learning-sharing-ideas-networking-and-connecting-/979330008591147/
💡 Why attend: Google-backed dev summit in Lesotho for skills, community and regional connections

🌍 LabLab Next Hackathon
📅 TBA | 📍 Remote (lablab.ai) | Free
🏆 Entry to 6-week NEXT accelerator | ⏰ TBA
👥 Who: Startup founders, developers with prototypes/MVPs | 🔗 https://lablab.ai/ai-hackathons/lablab-next-create-your-startup
💡 Why attend: Win a spot in lablab.ai's hands-on accelerator to take your prototype to market

🌍 Devpost AI Hackathons
📅 Rolling (multiple live hackathons) | 📍 Remote (devpost.com) | Free
🏆 Cash, cloud credits, corporate exposure per hackathon | ⏰ Rolling deadlines
👥 Who: AI/ML developers, researchers, students | 🔗 https://devpost.com/c/artificial-intelligence
💡 Why attend: Single hub to discover and enter dozens of live AI hackathons with real prizes

4 free · 0 paid · 2 remote global
TechCabal Builder's List 2025 | 2026-12-10 | https://techcabal.com/2026/12/08/techcabal-daily-builders-assemble/

4 free · 0 paid · 2 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-08T06:16:23.581Z] Queued — 0 tasks ahead (cap 2 running at once).
[2026-12-08T06:18:21.524Z] Started after 118s in the task queue.
[2026-12-08T06:18:21.526Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-08T06:18:21.526Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-08T06:18:24.706Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-08T06:18:27.232Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-08T06:18:27.305Z] [history] 230 URLs posted in last 7d
[2026-12-08T06:18:27.307Z] [history] skip already-posted ai-hackathon-2026.devpost.com
[2026-12-08T06:18:27.307Z] [history] skip already-posted learn-ai-basics.devpost.com
[2026-12-08T06:18:27.307Z] [history] skip already-posted paypalaihackathon.devpost.com
[2026-12-08T06:18:27.307Z] [history] skip already-posted lablab.ai
[2026-12-08T06:18:27.307Z] [history] skip already-posted gdg.community.dev
[2026-12-08T06:18:27.307Z] [history] skip already-posted sessionize.com
[2026-12-08T06:18:27.312Z] [filter] deduped 22 → 16 (spam/history removed)
[2026-12-08T06:18:27.581Z] [enrich] theverge.com 108 → 1009 chars
[2026-12-08T06:18:27.590Z] [enrich] theverge.com 100 → 1001 chars
[2026-12-08T06:18:27.597Z] [enrich] simonwillison.net 136 → 1037 chars
[2026-12-08T06:18:27.849Z] [enrich] ventureburn.com 91 → 763 chars
[2026-12-08T06:18:27.868Z] [enrich] ventureburn.com 91 → 753 chars
[2026-12-08T06:18:27.870Z] [enrich] ventureburn.com 91 → 754 chars
[2026-12-08T06:18:31.099Z] [enrich] techcabal.com 69 → 970 chars
[2026-12-08T06:18:39.654Z] [enrich] arstechnica.com 102 → 1003 chars
[2026-12-08T06:18:39.654Z] Formatting 16 event candidates into the scan table.
[2026-12-08T06:21:04.746Z] [tracker] 3 deadlines tracked
[2026-12-08T06:21:04.749Z] [metrics] events candidates=16 picked=https://lablab.ai/ai-hackathons/lablab-next-create-your-startup score=? domains=simonwillison.net,theverge.com,arstechnica.com,theverge.com,ventureburn.com,ventureburn.com,ventureburn.com,techcabal.com
[2026-12-08T06:21:05.579Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
