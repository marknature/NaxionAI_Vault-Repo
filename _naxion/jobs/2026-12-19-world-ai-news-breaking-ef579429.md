---
type: job
title: World AI news — BREAKING
slug: world-ai-news-breaking-ef579429
created: 2026-12-19T08:33:22.011Z
jobId: ef579429-978e-47dc-a083-2435cf1781ec
status: failed
template: world-ai-news
persona: naxie
personaName: Naxie
startedAt: 2026-12-19T07:13:30.181Z
finishedAt: 2026-12-19T08:33:22.009Z
---

# World AI news — BREAKING

- **Status:** failed
- **Template:** world-ai-news
- **Started:** 2026-12-19T07:13:30.181Z
- **Finished:** 2026-12-19T08:33:22.009Z
- **Title:** World AI news — BREAKING

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep RSS + web — `pipeline` (4781.7s)
2. ✓ Dedupe + enrich — `pipeline` (4781.8s)
3. ✓ Quality rank — `pipeline` (4791.7s)
4. · Build news card — `pipeline`
5. · Post to Telegram — `pipeline`

## Error
```
Timed out after 45 min (watchdog)
```

<details><summary>Log</summary>

```
[2026-12-19T07:13:30.283Z] Sweeping for today's World AI news (RSS + web search).
[2026-12-19T07:13:30.283Z] [world] quality pipeline: RSS (≤48h) + web search → dedupe → enrich → quality rank
[2026-12-19T07:13:35.389Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-19T08:33:12.010Z] [world] web search gathered 18 candidates (quality-filtered).
[2026-12-19T08:33:12.118Z] [history] 261 URLs posted in last 7d
[2026-12-19T08:33:12.714Z] [enrich] techcrunch.com 121 → 1022 chars
[2026-12-19T08:33:12.714Z] [enrich] techcrunch.com 103 → 1004 chars
[2026-12-19T08:33:13.332Z] [enrich] theverge.com 100 → 1001 chars
[2026-12-19T08:33:21.959Z] [enrich] arstechnica.com 103 → 1004 chars
[2026-12-19T08:33:21.986Z] [quality] scoring skipped: aborted before acquiring local LLM slot — keeping authority-sorted order
[2026-12-19T08:33:21.988Z] Picked 12 fresh candidates (top score 7) — drafting the daily card.
```
</details>
