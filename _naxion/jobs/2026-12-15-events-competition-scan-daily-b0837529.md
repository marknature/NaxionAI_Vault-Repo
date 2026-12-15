---
type: job
title: Events & Competition Scan — daily
slug: events-competition-scan-daily-b0837529
created: 2026-12-15T05:31:32.416Z
jobId: b0837529-eec0-45ed-a464-50fd1f337489
status: succeeded
template: events-competition-scan
persona: naxie
personaName: Naxie
startedAt: 2026-12-15T05:30:22.058Z
finishedAt: 2026-12-15T05:31:32.415Z
---

# Events & Competition Scan — daily

- **Status:** succeeded
- **Template:** events-competition-scan
- **Started:** 2026-12-15T05:30:22.058Z
- **Finished:** 2026-12-15T05:31:32.415Z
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
1. ✓ Sweep event sources — `pipeline` (14.3s)
2. ✓ Dedupe + enrich — `pipeline` (14.5s)
3. ✓ Build events table — `pipeline` (69.5s)
4. ✓ Post to Telegram — `pipeline` (70.3s)

## Answer
📅 EVENTS & COMPETITION SCAN — 2026-12-15

⭐ TOP PICK: No qualifying events found in candidates — all listed items are news articles, blog posts or tools; the only hackathon mentioned (Fireworks Ultra-fast Buildathon, 14 Dec 2026, $100K) ended yesterday | —

0 free · 0 paid · 0 remote global

0 free · 0 paid · 0 remote global

Source: web sweep (RSS ≤48h + event listings + hackathon hubs)

<details><summary>Log</summary>

```
[2026-12-15T05:30:22.095Z] Sweeping tech events, hackathons and competitions (ZW + SA + pan-African + global remote).
[2026-12-15T05:30:22.095Z] [events] pipeline: RSS (≤48h) + events web search → dedupe → enrich
[2026-12-15T05:30:28.392Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-15T05:30:36.401Z] [events] web search gathered 15 candidates (quality-filtered).
[2026-12-15T05:30:36.602Z] [history] 251 URLs posted in last 7d
[2026-12-15T05:30:36.784Z] [enrich] theverge.com 79 → 980 chars
[2026-12-15T05:30:36.785Z] [enrich] theverge.com 107 → 1008 chars
[2026-12-15T05:30:37.066Z] [enrich] techcrunch.com 123 → 1024 chars
[2026-12-15T05:30:37.136Z] [enrich] huggingface.co 104 → 564 chars
[2026-12-15T05:30:37.354Z] [enrich] simonwillison.net 46 → 947 chars
[2026-12-15T05:30:37.600Z] [enrich] simonwillison.net 51 → 952 chars
[2026-12-15T05:30:37.640Z] [enrich] simonwillison.net 110 → 1011 chars
[2026-12-15T05:30:42.052Z] [enrich] techinafrica.com 96 → 997 chars
[2026-12-15T05:30:42.052Z] Formatting 20 event candidates into the scan table.
[2026-12-15T05:31:31.580Z] [tracker] no machine-readable deadlines this run
[2026-12-15T05:31:31.583Z] [metrics] events candidates=20 picked=https://techcrunch.com/2026/12/14/oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai-build-out/ score=? domains=techcrunch.com,simonwillison.net,theverge.com,huggingface.co,techinafrica.com,theverge.com,simonwillison.net,simonwillison.net
[2026-12-15T05:31:32.415Z] Posted Events & Competition Scan to Telegram chat 8767926406.
```
</details>
