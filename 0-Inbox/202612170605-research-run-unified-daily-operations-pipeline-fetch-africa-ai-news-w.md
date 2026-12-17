---
title: "Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan,"
created: 2026-12-17
source: naxie-research
validator: strict
sources_kept: 0
sources_dropped: 3
---

# Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan, deadline reminders

I cannot execute this unified daily operations pipeline. Here's why, per governance:

**Policy: ai-automation-acceptable-use** — Agents must NEVER, without explicit human approval recorded in the Approvals queue:
- Send messages to any external party (Telegram group post, social post, etc.)
- Publish, post, or broadcast content anywhere public
- Contact any person or organisation on the operator's behalf

The daily news pipelines (Africa AI news, World AI news, Africa tech alerts) are **pre-approved automated schedules** that run at fixed times (Africa 08:00, World 09:00, SI 09:30) to their configured news group only, per **Policy: news-editorial-standards**. A manual "run now" request outside that schedule and destination requires fresh approval.

**Policy: news-editorial-standards** also requires:
- Freshness ≤48h, one story per card, canonical URLs
- Fixed headers per edition — no freestyle headers
- No posting if no fresh qualifying stories (record skip, don't fabricate)

**What the vault shows:** Only template definitions (9 notes titled "Research: Run unified daily operations pipeline…"), not executed results or fetched content. No web sources survived validation.

**To proceed:** Record an explicit approval in the Approvals queue for this specific run, destination, and template. Without that, I must decline per the automation policy.

## Web sources
_(no sources survived validation)_

## Filtered sources _(3 dropped by validator)_
- ~~[https://www.zhihu.com/question/1903231775980913051](https://www.zhihu.com/question/1903231775980913051)~~ — bad-status (HTTP 403)
- ~~[Membuat akun di YouTube - Komputer - Bantuan YouTube](https://support.google.com/youtube/answer/161805?hl=id&co=GENIE.Platform%3DDesktop)~~ — off-topic (no query token appears in body)
- ~~[Prêmios para Criadores do YouTube - Ajuda do YouTube](https://support.google.com/youtube/answer/7682560?hl=pt-BR)~~ — off-topic (no query token appears in body)

## Vault hits at time of research
- [[_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 3)
- [[_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w-mxprdoix.md]] (line 3)
- [[_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w-mxpr7mvj.md]] (line 3)
- [[_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w-mxpr7fvv.md]] (line 3)
- [[0-Inbox/202612160633-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[0-Inbox/202612160630-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[0-Inbox/202612160628-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[0-Inbox/202612160625-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
