---
type: job
title: Weekend AI digest
slug: weekend-ai-digest-deef9f26
created: 2026-12-06T07:02:33.598Z
jobId: deef9f26-e30c-458f-804d-d1ea92ce81c1
status: succeeded
template: weekend-digest
persona: naxie
personaName: Naxie
startedAt: 2026-12-06T07:00:03.494Z
finishedAt: 2026-12-06T07:02:33.598Z
---

# Weekend AI digest

- **Status:** succeeded
- **Template:** weekend-digest
- **Started:** 2026-12-06T07:00:03.494Z
- **Finished:** 2026-12-06T07:02:33.598Z
- **Title:** Weekend AI digest

## Inputs
```json
{
  "chatId": "8767926406"
}
```

### Steps
1. ✓ Sweep all feeds — `pipeline` (13.5s)
2. ✓ Dedupe + rank — `pipeline` (129.1s)
3. ✓ Build weekend card — `pipeline` (149.4s)
4. ✓ Post to Telegram — `pipeline` (150.1s)

## Answer
🌴 WEEKEND AI DIGEST — 2026-12-06
OpenAI and Anthropic found ‘weaknesses’ in internet cryptography
Enjoy your weekend — stay curious and offline where it counts.

<details><summary>Log</summary>

```
[2026-12-06T07:00:03.502Z] Weekend sweep: Africa + World queries in one pass.
[2026-12-06T07:00:13.245Z] [weekend] web search gathered 18 candidates (quality-filtered).
[2026-12-06T07:00:16.972Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-06T07:00:16.983Z] [history] 225 URLs posted in last 7d
[2026-12-06T07:00:16.983Z] [history] skip already-posted techcrunch.com
[2026-12-06T07:00:16.983Z] [history] skip already-posted daily.dev
[2026-12-06T07:00:16.983Z] [history] skip already-posted daily.dev
[2026-12-06T07:00:16.983Z] [history] skip already-posted app.daily.dev
[2026-12-06T07:00:16.983Z] [history] skip already-posted daily.dev
[2026-12-06T07:00:16.983Z] [history] skip already-posted whitehouse.gov
[2026-12-06T07:00:16.983Z] [history] skip already-posted medium.com
[2026-12-06T07:00:16.985Z] [filter] deduped 26 → 19 (spam/history removed)
[2026-12-06T07:00:16.986Z] [enrich] blog.google 144 → 1045 chars
[2026-12-06T07:00:17.233Z] [enrich] simonwillison.net 117 → 1018 chars
[2026-12-06T07:00:17.252Z] [enrich] theverge.com 95 → 996 chars
[2026-12-06T07:00:17.366Z] [enrich] itweb.africa 140 → 1041 chars
[2026-12-06T07:00:20.164Z] [enrich] daily.dev 125 → 1026 chars
[2026-12-06T07:00:26.522Z] [enrich] arstechnica.com 96 → 997 chars
[2026-12-06T07:02:12.572Z] [quality] scored 12 candidates — top: #7:9 The Verge exclusive on OpenAI/Anthropic  | #4:7 Fresh release of AI assistant for SQLite | #10:7 Simon Willison releases datasette-llm 0.
[2026-12-06T07:02:12.572Z] Picked 3 stories for the weekend card.
[2026-12-06T07:02:32.912Z] [metrics] weekend candidates=19 picked=https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography score=9 domains=theverge.com,simonwillison.net,simonwillison.net,arstechnica.com,theverge.com,theverge.com,fbi.gov,facebook.com
[2026-12-06T07:02:33.598Z] Posted weekend digest to Telegram chat 8767926406.
```
</details>
