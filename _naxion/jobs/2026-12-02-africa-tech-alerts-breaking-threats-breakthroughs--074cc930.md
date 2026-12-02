---
type: job
title: Africa Tech Alerts — BREAKING (threats & breakthroughs)
slug: africa-tech-alerts-breaking-threats-breakthroughs--074cc930
created: 2026-12-02T10:32:49.768Z
jobId: 074cc930-5a54-4d16-bf30-6219c8652dca
status: succeeded
template: africa-tech-alerts
persona: naxie
personaName: Naxie
startedAt: 2026-12-02T10:30:25.551Z
finishedAt: 2026-12-02T10:32:49.767Z
---

# Africa Tech Alerts — BREAKING (threats & breakthroughs)

- **Status:** succeeded
- **Template:** africa-tech-alerts
- **Started:** 2026-12-02T10:30:25.551Z
- **Finished:** 2026-12-02T10:32:49.767Z
- **Title:** Africa Tech Alerts — BREAKING (threats & breakthroughs)

## Inputs
```json
{
  "dailyDigest": true,
  "chatId": "-1004307136262"
}
```

### Steps
1. ✓ Sweep threats + breakthroughs — `pipeline` (7.1s)
2. ✓ Dedupe + enrich — `pipeline` (7.2s)
3. ✓ Quality rank — `pipeline` (63.4s)
4. ✓ Build alerts card — `pipeline` (143.4s)
5. ✓ Post to Telegram — `pipeline` (144.2s)

## Answer
⚡ AFRICA TECH ALERTS — Daily

Chowdeck raises $21M Series B to expand food delivery across Africa

Nigerian food delivery startup Chowdeck has secured a $21 million Series B funding round to scale its operations across the continent. The investment will fuel geographic expansion and strengthen its logistics network. This marks one of the largest recent funding rounds for an African food-tech company.

Why it matters
The deal signals sustained investor confidence in African consumer tech despite global funding headwinds. It also highlights the growing maturity of the continent's logistics and last-mile delivery infrastructure.

📰 Read more: https://ventureburn.com/chowdeck-raises-21m-series-b-africa-expansion/

#Africa #TechAlerts #AINews #Funding #FoodTech #Startup

Source: RSS ≤48h + web search (threats + breakthroughs)
Story: **Chowdeck raises $21M Series B to expand food delivery across Africa:** [Ventureburn · 2026-12-02] Chowdeck Raises $21M Series B to Expand Food Delivery Across Africa — https://ventureburn.com/chowdeck-raises-21m-series-b-africa-expansion/

<details><summary>Log</summary>

```
[2026-12-02T10:30:25.593Z] Sweeping for dangerous or amazing tech in, around and to Africa.
[2026-12-02T10:30:25.593Z] [alerts] quality pipeline: RSS (≤48h) + threat/breakthrough search → dedupe → enrich → quality rank
[2026-12-02T10:30:31.215Z] [alerts] web search gathered 15 candidates (quality-filtered).
[2026-12-02T10:30:32.734Z] [rss/africa] curated feeds: 8 fresh items (≤48h).
[2026-12-02T10:30:32.790Z] [history] 214 URLs posted in last 7d
[2026-12-02T10:30:32.791Z] [history] skip already-posted techinafrica.com
[2026-12-02T10:30:32.798Z] [filter] deduped 23 → 22 (spam/history removed)
[2026-12-02T10:30:33.172Z] [enrich] blogs.nvidia.com 136 → 1037 chars
[2026-12-02T10:30:39.718Z] [enrich] iafrica.com 139 → 1040 chars
[2026-12-02T10:30:46.803Z] [enrich] daily.dev 147 → 1048 chars
[2026-12-02T10:30:46.928Z] [enrich] daily.dev 142 → 1043 chars
[2026-12-02T10:30:49.728Z] [enrich] daily.dev 146 → 1047 chars
[2026-12-02T10:30:50.303Z] [enrich] daily.dev 158 → 1059 chars
[2026-12-02T10:31:28.981Z] [quality] scored 12 candidates — top: #5:10 Meta $700K AI grant for Egypt/Kenya/Nige | #8:10 Andela x GitHub Developer Lab in South A | #10:10 South Africa AI policy reset — national 
[2026-12-02T10:31:28.981Z] Picked 12 fresh candidates (top score 10) — drafting the daily card.
[2026-12-02T10:32:48.967Z] [metrics] alerts candidates=12 picked=https://ventureburn.com/chowdeck-raises-21m-series-b-africa-expansion/ score=10 domains=iafrica.com,iafrica.com,iafrica.com,ventureburn.com,iafrica.com,youtube.com,linkedin.com,ml.co.ke
[2026-12-02T10:32:49.766Z] Posted Africa Tech Alerts to Telegram chat 8767926406.
```
</details>
