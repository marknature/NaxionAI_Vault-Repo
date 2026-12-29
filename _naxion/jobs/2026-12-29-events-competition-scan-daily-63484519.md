---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-63484519
created: 2026-12-29T05:30:36.341Z
jobId: 63484519-d008-4cdc-99bb-34a7a3a32318
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-29T05:30:09.704Z
finishedAt: 2026-12-29T05:30:36.333Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-29T05:30:09.704Z
- **Finished:** 2026-12-29T05:30:36.333Z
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
1. ✓ Sweep event sources — `pipeline` (11.6s)
2. ✓ Dedupe + enrich — `pipeline` (11.7s)
3. ✓ Build events table — `pipeline` (25.8s)
4. ✓ Post to Telegram — `pipeline` (26.6s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-29

⭐ TOP PICK: AI Valley Hackathon — the only hack with a firm kickoff date, giving teams a clear 4‑week runway to prototype AI solutions (kickoff Apr 19) | https://ai-valley-hackathon.devpost.com

📅 EVENTS & COMPETITION SCAN — 2026-12-29

AI Valley Hackathon — the only hack with a firm kickoff date, giving teams a clear 4‑week runway to prototype AI solutions (kickoff Apr 19) | https://ai-valley-hackathon.devpost.com

💻 The AI Hackathon
📅 TBA | 📍 Remote | Free
🏆 — | ⏰ Deadline TBA
👥 Who: AI developers, data‑scientists, ML hobbyists | 🔗 https://the-ai-hackathon.devpost.com
💡 Why attend: Build a showcase‑ready AI project with a month of uninterrupted coding time and gain visibility on Devpost’s global leaderboard.

💻 AI Valley Hackathon
📅 Apr 19 (111 days left) | 📍 Remote | Free
🏆 — | ⏰ Kickoff Apr 19 (111 days left)
👥 Who: Students, university researchers & indie developers | 🔗 https://ai-valley-hackathon.devpost.com
💡 Why attend: Get a structured 4‑week sprint, mentorship, and a chance to win exposure to AI‑focused investors.

💻 strAIght up! Hackathon
📅 TBA | 📍 Remote | Free
🏆 — | ⏰ Deadline TBA
👥 Who: Youth builders aged 15‑25 | 🔗 https://straight-up-hackathon.devpost.com
💡 Why attend: Join a hybrid AI hackathon designed for young talent to ship real‑world AI products in just one week.

3 free · 0 paid · 3 remote global

AI Valley Hackathon | 2027-04-19 | https://ai-valley-hackathon.devpost.com

3 free · 0 paid · 3 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-29T05:30:09.750Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-29T05:30:09.751Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-29T05:30:19.734Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-29T05:30:21.345Z] [events] web search gathered 15 candidates (quality-filtered).
[2026-12-29T05:30:21.416Z] [history] 269 URLs posted in last 7d
[2026-12-29T05:30:21.418Z] [history] skip already-posted lablab.ai
[2026-12-29T05:30:21.418Z] [history] skip already-posted gdg.community.dev
[2026-12-29T05:30:21.430Z] [filter] deduped 23 → 21 (spam/history removed)
[2026-12-29T05:30:21.604Z] [enrich] techcrunch.com 95 → 996 chars
[2026-12-29T05:30:21.896Z] [enrich] ventureburn.com 117 → 649 chars
[2026-12-29T05:30:21.903Z] [enrich] techcrunch.com 76 → 977 chars
[2026-12-29T05:30:21.969Z] [enrich] ventureburn.com 111 → 686 chars
[2026-12-29T05:30:22.006Z] [enrich] ventureburn.com 79 → 765 chars
[2026-12-29T05:30:22.409Z] [enrich] techinafrica.com 109 → 585 chars
[2026-12-29T05:30:29.156Z] [enrich] techinafrica.com 109 → 1010 chars
[2026-12-29T05:30:31.781Z] [enrich] arstechnica.com 75 → 179 chars
[2026-12-29T05:30:31.781Z] Formatting 20 event candidates into the scan table.
[2026-12-29T05:30:35.507Z] [tracker] 1 deadlines tracked
[2026-12-29T05:30:35.516Z] [metrics] events candidates=20 picked=https://ai-valley-hackathon.devpost.com score=? domains=ventureburn.com,ventureburn.com,techinafrica.com,techinafrica.com,techcrunch.com,ventureburn.com,techcrunch.com,arstechnica.com
[2026-12-29T05:30:36.332Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
