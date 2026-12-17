---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-489d9f5f
created: 2026-12-17T05:44:26.318Z
jobId: 489d9f5f-f598-460f-aed4-fe4d27a65b8a
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-17T05:42:29.599Z
finishedAt: 2026-12-17T05:44:26.317Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-17T05:42:29.599Z
- **Finished:** 2026-12-17T05:44:26.317Z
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
1. ✓ Sweep event sources — `pipeline` (55.7s)
2. ✓ Dedupe + enrich — `pipeline` (55.9s)
3. ✓ Build events table — `pipeline` (115.6s)
4. ✓ Post to Telegram — `pipeline` (116.5s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-17

⭐ TOP PICK: Africa AiPreneur Prize — continent's biggest AI startup purse ($300k) with Cassava/AISCA backing; applications open now | https://www.techinafrica.com/cassava-technologies-and-aisca-launch-the-africa-aipreneur-prize-with-300k-for-the-winning-ai-startup/

📅 EVENTS & COMPETITION SCAN — 2026-12-17
Africa AiPreneur Prize — continent's biggest AI startup purse ($300k) with Cassava/AISCA backing; applications open now | https://www.techinafrica.com/cassava-technologies-and-aisca-launch-the-africa-aipreneur-prize-with-300k-for-the-winning-ai-startup/

🚀 Africa AiPreneur Prize
📅 TBA (launched Dec 16) | 📍 Pan-African (hybrid/remote) | Free
🏆 $300k for winning AI startup | ⏰ Deadline: TBA
👥 Who: African AI startups, founders | 🔗 https://www.techinafrica.com/cassava-technologies-and-aisca-launch-the-africa-aipreneur-prize-with-300k-for-the-winning-ai-startup/
💡 Why attend: Continent's largest AI startup prize — $300k equity-free capital plus Cassava/AISCA network

🌍 Fireworks Ultra-fast Buildathon
📅 Dec 16–22, 2026 (5 days left) | 📍 Remote (Global) | Free
🏆 $100K prize pool | ⏰ Deadline: TBA
👥 Who: Developers, builders, AI enthusiasts | 🔗 https://simonwillison.net/2026/Dec/16/datasette-enrichments/
💡 Why attend: Win share of $100K in 7-day global buildathon shipping real AI projects

2 free · 0 paid · 1 remote global
Fireworks Ultra-fast Buildathon | 2026-12-16 | https://simonwillison.net/2026/Dec/16/datasette-enrichments/

2 free · 0 paid · 1 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-17T05:42:29.800Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-17T05:42:29.800Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-17T05:43:21.478Z] [events] web search gathered 14 candidates (quality-filtered).
[2026-12-17T05:43:25.537Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-17T05:43:25.653Z] [history] 256 URLs posted in last 7d
[2026-12-17T05:43:25.654Z] [history] skip already-posted claude.com
[2026-12-17T05:43:25.659Z] [filter] deduped 22 → 21 (spam/history removed)
[2026-12-17T05:43:25.823Z] [enrich] techcrunch.com 95 → 996 chars
[2026-12-17T05:43:25.834Z] [enrich] techcrunch.com 89 → 990 chars
[2026-12-17T05:43:25.842Z] [enrich] techcrunch.com 120 → 1021 chars
[2026-12-17T05:43:25.845Z] [enrich] techcrunch.com 101 → 1002 chars
[2026-12-17T05:43:25.848Z] [enrich] techinafrica.com 133 → 532 chars
[2026-12-17T05:43:26.743Z] [enrich] simonwillison.net 77 → 978 chars
[2026-12-17T05:43:26.753Z] [enrich] simonwillison.net 57 → 958 chars
[2026-12-17T05:43:26.807Z] [enrich] techinafrica.com 125 → 608 chars
[2026-12-17T05:43:26.807Z] Formatting 20 event candidates into the scan table.
[2026-12-17T05:44:25.441Z] [tracker] 3 deadlines tracked
[2026-12-17T05:44:25.446Z] [metrics] events candidates=20 picked=https://www.techinafrica.com/cassava-technologies-and-aisca-launch-the-africa-aipreneur-prize-with-300k-for-the-winning-ai-startup/ score=? domains=techinafrica.com,techinafrica.com,techcrunch.com,techcrunch.com,techcrunch.com,techcrunch.com,simonwillison.net,simonwillison.net
[2026-12-17T05:44:26.317Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
