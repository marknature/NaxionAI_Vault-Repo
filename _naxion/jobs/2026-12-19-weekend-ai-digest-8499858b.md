---
type: job
title: Weekend AI digest
slug: weekend-ai-digest-8499858b
created: 2026-12-19T08:33:15.675Z
jobId: 8499858b-84aa-4824-85e1-549844f3eacd
status: failed
template: weekend-digest
persona: naxie
personaName: Naxie
startedAt: 2026-12-19T07:13:30.341Z
finishedAt: 2026-12-19T08:33:15.675Z
---

# Weekend AI digest

- **Status:** failed
- **Template:** weekend-digest
- **Started:** 2026-12-19T07:13:30.341Z
- **Finished:** 2026-12-19T08:33:15.675Z
- **Title:** Weekend AI digest

## Inputs
```json
{
  "chatId": "8767926406"
}
```

### Steps
1. ✓ Sweep all feeds — `pipeline` (4780.3s)
2. ✓ Dedupe + rank — `pipeline` (4785.3s)
3. · Build weekend card — `pipeline`
4. · Post to Telegram — `pipeline`

## Error
```
Timed out after 45 min (watchdog)
```

<details><summary>Log</summary>

```
[2026-12-19T07:13:30.392Z] Weekend sweep: Africa + World queries in one pass.
[2026-12-19T07:13:35.636Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-19T08:33:10.717Z] [weekend] web search gathered 14 candidates (quality-filtered).
[2026-12-19T08:33:10.828Z] [history] 261 URLs posted in last 7d
[2026-12-19T08:33:10.830Z] [history] skip already-posted daily.dev
[2026-12-19T08:33:10.840Z] [filter] deduped 22 → 21 (spam/history removed)
[2026-12-19T08:33:11.598Z] [enrich] techcrunch.com 121 → 1022 chars
[2026-12-19T08:33:11.606Z] [enrich] techcrunch.com 103 → 1004 chars
[2026-12-19T08:33:14.764Z] [enrich] daily.dev 600 → 1100 chars
[2026-12-19T08:33:14.795Z] [enrich] daily.dev 600 → 1100 chars
[2026-12-19T08:33:14.810Z] [enrich] daily.dev 600 → 1100 chars
[2026-12-19T08:33:14.827Z] [enrich] daily.dev 465 → 1100 chars
[2026-12-19T08:33:15.656Z] [quality] scoring skipped: aborted before acquiring local LLM slot — keeping authority-sorted order
[2026-12-19T08:33:15.657Z] Picked 3 stories for the weekend card.
```
</details>
