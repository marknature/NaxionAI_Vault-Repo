---
type: job
title: Africa AI news — BREAKING
slug: africa-ai-news-breaking-b29b34f2
created: 2026-11-28T06:09:00.227Z
jobId: b29b34f2-43b2-4069-ade3-76f1fc44f838
status: failed
template: africa-ai-news
persona: naxie
personaName: Naxie
startedAt: 2026-11-28T06:00:09.883Z
finishedAt: 2026-11-28T06:09:00.226Z
---

# Africa AI news — BREAKING

- **Status:** failed
- **Template:** africa-ai-news
- **Started:** 2026-11-28T06:00:09.883Z
- **Finished:** 2026-11-28T06:09:00.226Z
- **Title:** Africa AI news — BREAKING

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep RSS + web + leads — `pipeline` (7.8s)
2. ✓ Dedupe + enrich — `pipeline` (7.8s)
3. ✓ Quality rank — `pipeline` (409.0s)
4. · Build news card — `pipeline`
5. · Post to Telegram — `pipeline`

## Error
```
terminated
```

<details><summary>Log</summary>

```
[2026-11-28T06:00:09.895Z] Sweeping for today's Africa/AI news (web + innovation leads).
[2026-11-28T06:00:09.895Z] [africa] quality pipeline: RSS (≤48h) + web search + innovation leads → dedupe → enrich → quality rank
[2026-11-28T06:00:17.517Z] [africa] web search gathered 15 candidates (quality-filtered).
[2026-11-28T06:00:17.646Z] [rss/africa] curated feeds: 8 fresh items (≤48h).
[2026-11-28T06:00:17.693Z] [history] 201 URLs posted in last 7d
[2026-11-28T06:00:17.694Z] [history] skip already-posted techinafrica.com
[2026-11-28T06:00:17.694Z] [history] skip already-posted techinafrica.com
[2026-11-28T06:00:17.694Z] [history] skip already-posted daily.dev
[2026-11-28T06:00:17.694Z] [history] skip already-posted daily.dev
[2026-11-28T06:00:17.694Z] [history] skip already-posted daily.dev
[2026-11-28T06:00:17.694Z] [history] skip already-posted app.daily.dev
[2026-11-28T06:00:17.694Z] [history] skip already-posted iafrica.com
[2026-11-28T06:00:17.694Z] [history] skip already-posted africaainews.com
[2026-11-28T06:00:17.694Z] [history] skip already-posted iafrica.com
[2026-11-28T06:00:17.695Z] [filter] deduped 23 → 14 (spam/history removed)
[2026-11-28T06:00:18.633Z] [enrich] techinafrica.com 116 → 552 chars
[2026-11-28T06:00:18.651Z] [enrich] techinafrica.com 139 → 558 chars
[2026-11-28T06:00:26.036Z] [enrich] daily.dev 125 → 1026 chars
[2026-11-28T06:00:27.213Z] [enrich] techinafrica.com 148 → 1049 chars
[2026-11-28T06:00:27.455Z] [enrich] techinafrica.com 118 → 1019 chars
[2026-11-28T06:00:27.493Z] [enrich] techinafrica.com 122 → 1023 chars
[2026-11-28T06:06:58.801Z] [quality] scoring skipped: terminated — keeping authority-sorted order
[2026-11-28T06:06:58.849Z] Picked 12 fresh candidates (top score 7) — drafting the daily card.
[2026-11-28T06:09:00.226Z] error: terminated
```
</details>
