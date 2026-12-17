---
title: "Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan,"
created: 2026-12-16
source: naxie-research
validator: strict
sources_kept: 0
sources_dropped: 0
---

# Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan, deadline reminders

**Answer: This is a pipeline execution request, not a research question — I cannot run pipelines.**

### What the unified daily operations pipeline does
The template `_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md` defines a custom run that bundles five scheduled templates:
- **africa-ai-news** (scheduled 08:00) — Africa-focused AI news digest
- **world-ai-news** (scheduled 09:00) — Global AI news digest  
- **africa-tech-alerts** — Africa tech funding/ecosystem alerts
- **events-competition-scan** — Upcoming AI events & competitions
- **deadline-reminders** — Internal deadline notifications

Each writes to its configured destination (Telegram news group for the first three; internal channels for the last two) per the **news-editorial-standards** policy.

### Known issues from last weekly reflection (2026-12-13)
- **2 timeouts**: `africa-tech-alerts` and `events-competition-scan` exceeded the 600 s budget [_naxion/weekly-improvements/2026-12-13.md:15]
- **Tracking gap**: 4 `insights:general-task` tasks recorded 0 s duration — neither succeeded nor failed
- **Multiple templates** over the 600 s performance budget

### How to actually run it
Use the platform’s scheduler or CLI:
```bash
# Trigger the custom template by ID
naxion run custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w
```
Or wait for the individual scheduled runs (08:00 / 09:00 Africa/World digests; others on their own cron).

### Governance reminders
- **ai-automation-acceptable-use**: No external posts without approval — the scheduled digests are pre-approved for their configured Telegram group only.
- **news-editorial-standards**: Freshness ≤48 h, one story per card, real canonical URLs, fixed headers. No fabrication to fill slots.
- **information-security-handling**: No personal data in public cards; redact unless explicitly approved.

If you need a research summary of *what the last runs produced*, point me at the vault notes or Telegram message exports and I’ll synthesise.

## Web sources
_(no sources survived validation)_

## Vault hits at time of research
- [[_naxion/templates/2026-12-16-custom-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 3)
- [[0-Inbox/202612160628-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[0-Inbox/202612160625-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-13.md]] (line 15)
