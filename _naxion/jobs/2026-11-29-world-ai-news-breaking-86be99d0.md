---
type: job
title: World AI news — BREAKING
slug: world-ai-news-breaking-86be99d0
created: 2026-11-29T07:01:35.015Z
jobId: 86be99d0-a620-42d7-9361-347e98655838
status: succeeded
template: world-ai-news
persona: naxie
personaName: Naxie
startedAt: 2026-11-29T07:00:08.687Z
finishedAt: 2026-11-29T07:01:35.015Z
---

# World AI news — BREAKING

- **Status:** succeeded
- **Template:** world-ai-news
- **Started:** 2026-11-29T07:00:08.687Z
- **Finished:** 2026-11-29T07:01:35.015Z
- **Title:** World AI news — BREAKING

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep RSS + web — `pipeline` (13.0s)
2. ✓ Dedupe + enrich — `pipeline` (13.0s)
3. ✓ Quality rank — `pipeline` (59.0s)
4. ✓ Build news card — `pipeline` (85.6s)
5. ✓ Post to Telegram — `pipeline` (86.3s)

## Answer
🧠 DAILY SUPER INTELLIGENCE / AI NEWS — World

Anthropic denies Claude trained to sabotage work

TechCrunch reports that Anthropic has denied claims its AI model Claude is "trained to sabotage work." The denial comes amid scrutiny over AI alignment and safety practices. Anthropic, a leading AI safety company, pushed back on the characterization of its training methodology.

Why it matters
This matters because it highlights ongoing debates about AI transparency and whether models can be trusted to act in users' interests. The denial underscores the importance of clear communication around AI training objectives.

📰 Read more: https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/

#WorldNews #AI #AINews #Anthropic #Claude #AISafety

Source: RSS ≤48h + web search
Story: **Anthropic denies Claude trained to sabotage work:** [TechCrunch AI · 2026-11-28] Anthropic denies that Claude is ‘trained to sabotage work’ Anthropic denies that Claude is ‘trained to sabotage work’ | TechCrunch — https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/

<details><summary>Log</summary>

```
[2026-11-29T07:00:08.694Z] Sweeping for today's World AI news (RSS + web search).
[2026-11-29T07:00:08.694Z] [world] quality pipeline: RSS (≤48h) + web search → dedupe → enrich → quality rank
[2026-11-29T07:00:21.480Z] [rss/world] curated feeds: 8 fresh items (≤48h).
[2026-11-29T07:00:21.659Z] [world] web search gathered 14 candidates (quality-filtered).
[2026-11-29T07:00:21.682Z] [history] 203 URLs posted in last 7d
[2026-11-29T07:00:21.683Z] [history] skip already-posted whitehouse.gov
[2026-11-29T07:00:21.683Z] [history] skip already-posted blog.google
[2026-11-29T07:00:21.683Z] [history] skip already-posted medium.com
[2026-11-29T07:00:21.684Z] [filter] deduped 22 → 19 (spam/history removed)
[2026-11-29T07:00:21.836Z] [enrich] theverge.com 100 → 1001 chars
[2026-11-29T07:00:21.927Z] [enrich] techcrunch.com 87 → 988 chars
[2026-11-29T07:00:21.978Z] [enrich] theverge.com 102 → 1003 chars
[2026-11-29T07:00:22.057Z] [enrich] theverge.com 80 → 981 chars
[2026-11-29T07:00:22.119Z] [enrich] ventureburn.com 86 → 772 chars
[2026-11-29T07:00:22.119Z] [enrich] ventureburn.com 87 → 790 chars
[2026-11-29T07:01:07.645Z] [quality] scored 12 candidates — top: #4:9 AI safety denial from top lab, high impa | #11:7 Potential major AI acquisition, credible | #5:5 EV truck funding, relevant but not AI.
[2026-11-29T07:01:07.646Z] Picked 12 fresh candidates (top score 9) — drafting the daily card.
[2026-11-29T07:01:34.278Z] [metrics] world candidates=12 picked=https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/ score=9 domains=techcrunch.com,calcalistech.com,ventureburn.com,newmarketpitch.com,govciomedia.com,dealroom.co,si.gov,fastcompany.com
[2026-11-29T07:01:35.014Z] Posted World BREAKING NEWS to Telegram chat -1004307136262.
```
</details>
