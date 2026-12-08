---
type: job
title: Weekend AI digest
slug: weekend-ai-digest-1895b899
created: 2026-12-05T07:02:27.887Z
jobId: 1895b899-a6a9-43fd-8bb1-65f598f46043
status: succeeded
template: weekend-digest
persona: naxie
personaName: Naxie
startedAt: 2026-12-05T07:00:12.978Z
finishedAt: 2026-12-05T07:02:27.887Z
---

# Weekend AI digest

- **Status:** succeeded
- **Template:** weekend-digest
- **Started:** 2026-12-05T07:00:12.978Z
- **Finished:** 2026-12-05T07:02:27.887Z
- **Title:** Weekend AI digest

## Inputs
```json
{
  "chatId": "8767926406"
}
```

### Steps
1. ✓ Sweep all feeds — `pipeline` (14.7s)
2. ✓ Dedupe + rank — `pipeline` (91.2s)
3. ✓ Build weekend card — `pipeline` (134.2s)
4. ✓ Post to Telegram — `pipeline` (134.9s)

## Answer
🌴 WEEKEND AI DIGEST — 2026-12-05
In new SEC filing, Nvidia faults its own bosses as Huang probe continues
Kick back and enjoy the weekend — see you Monday.

<details><summary>Log</summary>

```
[2026-12-05T07:00:12.989Z] Weekend sweep: Africa + World queries in one pass.
[2026-12-05T07:00:25.707Z] [weekend] web search gathered 16 candidates (quality-filtered).
[2026-12-05T07:00:27.679Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-12-05T07:00:27.692Z] [history] 221 URLs posted in last 7d
[2026-12-05T07:00:27.692Z] [history] skip already-posted theverge.com
[2026-12-05T07:00:27.692Z] [history] skip already-posted daily.dev
[2026-12-05T07:00:27.693Z] [history] skip already-posted daily.dev
[2026-12-05T07:00:27.693Z] [history] skip already-posted daily.dev
[2026-12-05T07:00:27.693Z] [history] skip already-posted app.daily.dev
[2026-12-05T07:00:27.693Z] [history] skip already-posted whitehouse.gov
[2026-12-05T07:00:27.693Z] [history] skip already-posted africaainews.com
[2026-12-05T07:00:27.693Z] [history] skip already-posted medium.com
[2026-12-05T07:00:27.695Z] [filter] deduped 24 → 16 (spam/history removed)
[2026-12-05T07:00:28.032Z] [enrich] simonwillison.net 100 → 1001 chars
[2026-12-05T07:00:28.181Z] [enrich] simonwillison.net 81 → 982 chars
[2026-12-05T07:00:28.391Z] [enrich] techcrunch.com 101 → 1002 chars
[2026-12-05T07:00:28.954Z] [enrich] techcrunch.com 82 → 983 chars
[2026-12-05T07:00:29.271Z] [enrich] blog.google 121 → 1022 chars
[2026-12-05T07:00:33.477Z] [enrich] daily.dev 125 → 1026 chars
[2026-12-05T07:01:44.210Z] [quality] scored 12 candidates — top: #3:9 Tier1 press, same-day SEC filing on Nvid | #5:9 Tier1 press, same-day OpenAI revenue rep | #7:8 Tier1 press, recent TSMC fab groundbreak
[2026-12-05T07:01:44.210Z] Picked 3 stories for the weekend card.
[2026-12-05T07:02:27.192Z] [metrics] weekend candidates=16 picked=https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/ score=9 domains=techcrunch.com,techcrunch.com,theverge.com,simonwillison.net,daily.dev,simonwillison.net,newsgram.com,si.gov
[2026-12-05T07:02:27.886Z] Posted weekend digest to Telegram chat 8767926406.
```
</details>
