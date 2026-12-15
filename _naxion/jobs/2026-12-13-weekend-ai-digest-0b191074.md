---
type: job
title: Weekend AI digest
slug: weekend-ai-digest-0b191074
created: 2026-12-13T07:03:11.945Z
jobId: 0b191074-3d95-47eb-ae35-971a85f23807
status: succeeded
template: weekend-digest
persona: naxie
personaName: Naxie
startedAt: 2026-12-13T07:00:27.194Z
finishedAt: 2026-12-13T07:03:11.945Z
---

# Weekend AI digest

- **Status:** succeeded
- **Template:** weekend-digest
- **Started:** 2026-12-13T07:00:27.194Z
- **Finished:** 2026-12-13T07:03:11.945Z
- **Title:** Weekend AI digest

## Inputs
```json
{
  "chatId": "8767926406"
}
```

### Steps
1. ✓ Sweep all feeds — `pipeline` (40.2s)
2. ✓ Dedupe + rank — `pipeline` (106.1s)
3. ✓ Build weekend card — `pipeline` (163.5s)
4. ✓ Post to Telegram — `pipeline` (164.7s)

## Answer
🌴 WEEKEND AI DIGEST — 2026-12-13
Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers
Enjoy the weekend — stay curious and offline where it counts.

<details><summary>Log</summary>

```
[2026-12-13T07:00:27.202Z] Weekend sweep: Africa + World queries in one pass.
[2026-12-13T07:00:45.858Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-13T07:01:07.425Z] [weekend] web search gathered 15 candidates (quality-filtered).
[2026-12-13T07:01:07.459Z] [history] 247 URLs posted in last 7d
[2026-12-13T07:01:07.459Z] [history] skip already-posted simonwillison.net
[2026-12-13T07:01:07.459Z] [history] skip already-posted britannica.com
[2026-12-13T07:01:07.459Z] [history] skip already-posted continenten.com
[2026-12-13T07:01:07.459Z] [history] skip already-posted openai.com
[2026-12-13T07:01:07.459Z] [history] skip already-posted ai.google
[2026-12-13T07:01:07.461Z] [filter] deduped 23 → 18 (spam/history removed)
[2026-12-13T07:01:07.463Z] [enrich] techcrunch.com 114 → 1015 chars
[2026-12-13T07:01:07.463Z] [enrich] techcrunch.com 94 → 995 chars
[2026-12-13T07:01:07.520Z] [enrich] theverge.com 89 → 990 chars
[2026-12-13T07:01:07.520Z] [enrich] theverge.com 95 → 996 chars
[2026-12-13T07:01:07.521Z] [enrich] techcrunch.com 74 → 975 chars
[2026-12-13T07:01:07.522Z] [enrich] theverge.com 78 → 979 chars
[2026-12-13T07:02:13.290Z] [quality] scored 12 candidates — top: #1:9 High-impact AI safety policy story from  | #5:8 Novel research using games to thwart AI  | #6:8 Significant business signal for leading 
[2026-12-13T07:02:13.290Z] Picked 3 stories for the weekend card.
[2026-12-13T07:03:10.675Z] [metrics] weekend candidates=18 picked=https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/ score=9 domains=techcrunch.com,theverge.com,techcrunch.com,techcrunch.com,theverge.com,ontheworldmap.com,newzimbabwe.com,en.wikipedia.org
[2026-12-13T07:03:11.945Z] Posted weekend digest to Telegram chat 8767926406.
```
</details>
