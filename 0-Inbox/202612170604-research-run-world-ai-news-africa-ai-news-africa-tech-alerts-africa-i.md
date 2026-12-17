---
title: "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"
created: 2026-12-17
source: naxie-research
validator: strict
sources_kept: 0
sources_dropped: 0
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

I cannot execute these news pipelines directly. I'm a research synthesiser, not a task runner — and the governance policies place hard guardrails on when and how these editions publish.

**Key constraints from policy:**

| Policy | Constraint |
|--------|------------|
| **news-editorial-standards** | Daily editions post once per day at fixed schedules (Africa 08:00, World 09:00, SI 09:30) to the configured news group only. No extra editions, no duplicates within 7 days. Manual runs must pass the breaking-news gate (top score ≥ threshold) or they stay as drafts. |
| **ai-automation-acceptable-use** | Agents must never send messages to external parties (Telegram, email, social) or publish content anywhere public without explicit human approval recorded in the Approvals queue. Pre-approved schedules run only on their configured destination/template. |

**What the vault shows:**  
Multiple templates exist for a *custom parallel run* of these four pipelines (e.g., `custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz`), but those are research/planning notes — not execution triggers.

**To run them:**  
Use the platform's scheduler or the approved manual-trigger workflow (which will enforce the breaking-news gate and approval queue). If you need an off-schedule run, file an approval request first; the system will then execute the templates on their configured destinations.

## Web sources
_(no sources survived validation)_

## Vault hits at time of research
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilvco5.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilthrc.md]] (line 3)
- [[_naxion/templates/2026-12-16-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilvkva.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilyeqo.md]] (line 3)
- [[_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxiltaqg.md]] (line 3)
- [[0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md]] (line 2)
