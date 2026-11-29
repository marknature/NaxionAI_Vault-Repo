---
type: job
title: Weekend AI digest
slug: weekend-ai-digest-d46cab2d
created: 2026-11-29T07:01:16.168Z
jobId: d46cab2d-6f98-41ba-96af-469fdfa341ce
status: succeeded
template: weekend-digest
persona: naxie
personaName: Naxie
startedAt: 2026-11-29T07:00:08.698Z
finishedAt: 2026-11-29T07:01:16.168Z
---

# Weekend AI digest

- **Status:** succeeded
- **Template:** weekend-digest
- **Started:** 2026-11-29T07:00:08.698Z
- **Finished:** 2026-11-29T07:01:16.168Z
- **Title:** Weekend AI digest

## Inputs
```json
{
  "chatId": "8767926406"
}
```

### Steps
1. ✓ Sweep all feeds — `pipeline` (13.4s)
2. ✓ Dedupe + rank — `pipeline` (58.1s)
3. ✓ Build weekend card — `pipeline` (66.8s)
4. ✓ Post to Telegram — `pipeline` (67.5s)

## Answer
🌴 WEEKEND AI DIGEST — 2026-11-29
Anthropic denies that Claude is ‘trained to sabotage work’
Enjoy the weekend — see you Monday with more AI news.

<details><summary>Log</summary>

```
[2026-11-29T07:00:08.705Z] Weekend sweep: Africa + World queries in one pass.
[2026-11-29T07:00:20.971Z] [weekend] web search gathered 14 candidates (quality-filtered).
[2026-11-29T07:00:22.103Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-29T07:00:22.112Z] [history] 203 URLs posted in last 7d
[2026-11-29T07:00:22.112Z] [history] skip already-posted daily.dev
[2026-11-29T07:00:22.112Z] [history] skip already-posted daily.dev
[2026-11-29T07:00:22.112Z] [history] skip already-posted daily.dev
[2026-11-29T07:00:22.112Z] [history] skip already-posted app.daily.dev
[2026-11-29T07:00:22.112Z] [history] skip already-posted whitehouse.gov
[2026-11-29T07:00:22.112Z] [history] skip already-posted iafrica.com
[2026-11-29T07:00:22.112Z] [history] skip already-posted africaainews.com
[2026-11-29T07:00:22.113Z] [filter] deduped 22 → 15 (spam/history removed)
[2026-11-29T07:00:22.129Z] [enrich] theverge.com 102 → 1003 chars
[2026-11-29T07:00:22.134Z] [enrich] theverge.com 100 → 1001 chars
[2026-11-29T07:00:22.134Z] [enrich] ventureburn.com 87 → 790 chars
[2026-11-29T07:00:22.134Z] [enrich] techcrunch.com 87 → 988 chars
[2026-11-29T07:00:22.135Z] [enrich] ventureburn.com 86 → 772 chars
[2026-11-29T07:00:30.035Z] [enrich] daily.dev 125 → 1026 chars
[2026-11-29T07:01:06.835Z] [quality] scored 12 candidates — top: #5:8 Tier1 TechCrunch report on Anthropic den | #1:6 Global AI market projection relevant but | #6:5 Electric truck funding from Ventureburn;
[2026-11-29T07:01:06.835Z] Picked 3 stories for the weekend card.
[2026-11-29T07:01:15.480Z] [metrics] weekend candidates=15 picked=https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/ score=8 domains=techcrunch.com,daily.dev,ventureburn.com,govciomedia.com,si.gov,africa.businessinsider.com,thezimbabwemail.com,theverge.com
[2026-11-29T07:01:16.168Z] Posted weekend digest to Telegram chat 8767926406.
```
</details>
