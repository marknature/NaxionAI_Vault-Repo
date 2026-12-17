---
title: "Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan,"
created: 2026-12-16
source: naxie-research
validator: strict
sources_kept: 0
sources_dropped: 3
---

# Research: Run unified daily operations pipeline: fetch Africa AI news, World AI news, Africa tech alerts, events/competition scan, deadline reminders

Based on the available evidence, the unified daily operations pipeline has **known reliability issues** that would affect a manual run today:

**Current pipeline health (from weekly improvement audit):**
- **2 critical timeouts**: `africa-tech-alerts` and `events-competition-scan` both exceeded the 600s performance budget [vault:_naxion/weekly-improvements/2026-12-13.md]
- **Tracking gap**: 4 `insights:general-task` tasks recorded 0s duration — neither succeeded nor failed, indicating a metrics/execution gap [vault:_naxion/weekly-improvements/2026-12-13.md]
- **Multiple templates** consistently exceed the 600s budget (daily-briefing ~940s, general-task ~3179s, africa-ai-news ~847s) [vault:_naxion/weekly-improvements/2026-12-13.md]

**Governance constraints:**
- The news pipelines (Africa AI, World AI, Super Intelligence) are **pre-approved only for their scheduled times and configured destinations** (Telegram news group) per the News Editorial Standards policy. Manual/extra runs require fresh human approval in the Approvals queue.
- The AI Automation Acceptable-Use policy prohibits agents from sending external messages, posting to groups, or publishing content without explicit recorded approval.

**Recommendation:**  
Do not trigger a manual unified run outside the scheduled windows. The pipeline needs:
1. Timeout fixes for `africa-tech-alerts` and `events-competition-scan`
2. Investigation of the 4 stuck `general-task` entries (orphaned queue items vs. metrics bug)
3. Performance profiling to bring templates under the 600s budget

If you need a one-off digest, request approval via the Approvals queue for a specific destination/template — the scheduled 08:00/09:00/09:30 runs remain the only pre-authorised executions.

## Web sources
_(no sources survived validation)_

## Filtered sources _(3 dropped by validator)_
- ~~[13 African Black Soap Benefits: Acne, Stretch Marks, and More](https://www.healthline.com/health/beauty-skin-care/african-black-soap-benefits)~~ — off-topic (no query token appears in body)
- ~~[African black soap - Wikipedia](https://en.wikipedia.org/wiki/African_black_soap)~~ — off-topic (no query token appears in body)
- ~~[African Black Soap | Cleanse • Anti Acne • Black African Organics](https://www.blackafrican.co.za/product-category/face-care-for-melanin-rich-skin/african-black-soap/)~~ — off-topic (no query token appears in body)

## Vault hits at time of research
- [[0-Inbox/202612160625-research-run-unified-daily-operations-pipeline-fetch-africa-ai-news-w.md]] (line 2)
- [[_naxion/weekly-improvements/2026-12-13.md]] (line 15)
