---
type: job
title: Africa AI news — BREAKING
slug: africa-ai-news-breaking-a2393733
created: 2026-12-02T06:05:19.643Z
jobId: a2393733-d3b1-4df2-bd6f-f7a7c199b125
status: succeeded
template: africa-ai-news
persona: naxie
personaName: Naxie
startedAt: 2026-12-02T06:00:12.281Z
finishedAt: 2026-12-02T06:05:19.643Z
---

# Africa AI news — BREAKING

- **Status:** succeeded
- **Template:** africa-ai-news
- **Started:** 2026-12-02T06:00:12.281Z
- **Finished:** 2026-12-02T06:05:19.643Z
- **Title:** Africa AI news — BREAKING

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep RSS + web + leads — `pipeline` (6.4s)
2. ✓ Dedupe + enrich — `pipeline` (6.5s)
3. ✓ Quality rank — `pipeline` (69.0s)
4. ✓ Build news card — `pipeline` (110.8s)
5. ✓ Post to Telegram — `pipeline` (111.6s)

## Answer
🧠 DAILY AI NEWS — Africa

Chowdeck Raises $21 Million Series B Funding to Expand Into Emerging Markets Across Africa and Beyond

[Tech in Africa · 2026-12-01] Chowdeck Raises $21 Million Series B Funding to Expand Into Emerging Markets Across Africa and Beyond
👀 We just launched our WhatsApp channel. Want to get the latest news from the Tech in Africa? [Join here →](https://whatsapp.com/channel/0029Vb3xgMr42DcfICgi7T1N) Chowdeck Raises $21 Million Series B Funding to Expand Into Emerging Markets Across Africa and Beyond - 

Why it matters for Africa


📰 Read more: https://www.techinafrica.com/chowdeck-raises-21-million-series-b-funding-to-expand-into-emerging-markets-across-africa-and-beyond/

#AI #Africa #AINews

Source: web + innovation leads (RSS ≤48h + web + leads)
Story: **Chowdeck Raises $21 Million Series B Funding to Expand Into Emerging Markets Across Africa and Beyond:** [Tech in Africa · 2026-12-01] Chowdeck Raises $21 Million Series B Funding to Expand Into Emerging Markets Across Africa and Beyond 👀 We just launched our What — https://www.techinafrica.com/chowdeck-raises-21-million-series-b-funding-to-expand-into-emerging-markets-across-africa-and-beyond/

<details><summary>Log</summary>

```
[2026-12-02T06:00:12.282Z] Queued — 0 tasks ahead (cap 2 running at once).
[2026-12-02T06:03:28.069Z] Started after 196s in the task queue.
[2026-12-02T06:03:28.074Z] Sweeping for today's Africa/AI news (web + innovation leads).
[2026-12-02T06:03:28.074Z] [africa] quality pipeline: RSS (≤48h) + web search + innovation leads → dedupe → enrich → quality rank
[2026-12-02T06:03:29.215Z] [rss/africa] curated feeds: 8 fresh items (≤48h).
[2026-12-02T06:03:34.478Z] [africa] web search gathered 17 candidates (quality-filtered).
[2026-12-02T06:03:34.551Z] [history] 211 URLs posted in last 7d
[2026-12-02T06:03:34.551Z] [history] skip already-posted daily.dev
[2026-12-02T06:03:34.552Z] [history] skip already-posted daily.dev
[2026-12-02T06:03:34.552Z] [history] skip already-posted daily.dev
[2026-12-02T06:03:34.552Z] [history] skip already-posted app.daily.dev
[2026-12-02T06:03:34.552Z] [history] skip already-posted africaainews.com
[2026-12-02T06:03:34.559Z] [filter] deduped 25 → 20 (spam/history removed)
[2026-12-02T06:03:35.235Z] [enrich] iafrica.com 105 → 1006 chars
[2026-12-02T06:03:35.315Z] [enrich] iafrica.com 124 → 1025 chars
[2026-12-02T06:03:35.691Z] [enrich] wired.com 119 → 1020 chars
[2026-12-02T06:03:49.649Z] [enrich] daily.dev 125 → 1026 chars
[2026-12-02T06:03:50.756Z] [enrich] iafrica.com 104 → 1005 chars
[2026-12-02T06:03:51.036Z] [enrich] techinafrica.com 131 → 1032 chars
[2026-12-02T06:04:37.076Z] [quality] scored 0 candidates — top: #1:9  | #2:9  | #3:9 
[2026-12-02T06:04:37.076Z] Picked 12 fresh candidates (top score 9) — drafting the daily card.
[2026-12-02T06:05:18.889Z] [metrics] africa candidates=12 picked=https://www.techinafrica.com/chowdeck-raises-21-million-series-b-funding-to-expand-into-emerging-markets-across-africa-and-beyond/ score=9 domains=techinafrica.com,daily.dev,iafrica.com,wired.com,iafrica.com,iafrica.com,techcabal.com,ventureburn.com
[2026-12-02T06:05:19.642Z] Posted Africa BREAKING NEWS to Telegram chat 8767926406.
```
</details>
