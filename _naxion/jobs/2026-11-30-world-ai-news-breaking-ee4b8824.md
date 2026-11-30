---
type: job
title: World AI news — BREAKING
slug: world-ai-news-breaking-ee4b8824
created: 2026-11-30T07:01:14.394Z
jobId: ee4b8824-b9ad-438e-800f-8c1497374dda
status: succeeded
template: world-ai-news
persona: naxie
personaName: Naxie
startedAt: 2026-11-30T07:00:11.311Z
finishedAt: 2026-11-30T07:01:14.394Z
---

# World AI news — BREAKING

- **Status:** succeeded
- **Template:** world-ai-news
- **Started:** 2026-11-30T07:00:11.311Z
- **Finished:** 2026-11-30T07:01:14.394Z
- **Title:** World AI news — BREAKING

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep RSS + web — `pipeline` (62.9s)
2. ✓ Dedupe + enrich — `pipeline` (63.0s)
3. ✓ Quality rank — `pipeline` (63.1s)
4. · Build news card — `pipeline`
5. · Post to Telegram — `pipeline`

<details><summary>Log</summary>

```
[2026-11-30T07:00:11.332Z] Sweeping for today's World AI news (RSS + web search).
[2026-11-30T07:00:11.333Z] [world] quality pipeline: RSS (≤48h) + web search → dedupe → enrich → quality rank
[2026-11-30T07:01:14.366Z] [history] 208 URLs posted in last 7d
[2026-11-30T07:01:14.383Z] No fresh World news found today — skipping the post.
[2026-11-30T07:01:14.393Z] [metrics] world candidates=0 picked=none score=? domains=
```
</details>
