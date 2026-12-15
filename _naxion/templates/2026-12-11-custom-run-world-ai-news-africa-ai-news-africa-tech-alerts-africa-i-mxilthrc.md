---
type: template
title: Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilthrc)
slug: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilthrc
created: 2026-12-11T06:27:46.345Z
templateId: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilthrc
role: Custom
originTask: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilthrc)

Saved from chat: "Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel"

**Origin task:** Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel

## Saved plan

```json
{
  "steps": [
    {
      "tool": "research.deep",
      "args": {
        "query": "Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel",
        "depth": 3,
        "capture": true
      },
      "rationale": "research signal detected (\"news\") — fetching external sources before synth so the persona answer is grounded, not memory-only",
      "label": "Researching \"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief…\" — vault + web"
    },
    {
      "tool": "quality.check",
      "args": {
        "task": "Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel",
        "answer": "Based on the vault evidence, here's what the system knows about running these four pipelines in parallel:\n\n**Template & scheduling reality**\n- All four are distinct scheduled templates: `world-ai-news` (09:00), `africa-ai-news` (08:00), `africa-tech-alerts`, and `africa-intelligence-brief` each have their own cron schedules and configured Telegram destinations [_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3].\n- The **news-editorial-standards** policy binds each edition to its fixed daily slot and destination — \"no extra editions, no duplicate posts within 7 days.\" A manual parallel run would produce off-schedule editions, which the policy forbids unless the breaking-news gate is met (and even then, only as drafts).\n\n**Performance & reliability signals**\n- Pipeline steps dominate latency: 24 runs/day averaging 47–86 s each; `africa-ai-news` has hit 530 s, `africa-tech-alerts` 3.8 ks [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n- `peer.review` fails 100 % (3/3 runs) inside `general-task`; `evening-recap` has produced zero output on multiple days — silent failures that a parallel burst would amplify.\n- Previous `general-task` runs have stalled (SIGINT after 4.5 h, 0 s \"stuck\" tasks) [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n\n**Governance guardrails**\n- **ai-automation-acceptable-use**: Agents (including this one) cannot trigger posts or external sends without a recorded Approval. The scheduler owns the approved daily runs; a one-off parallel invocation needs fresh human approval.\n- **information-security-handling**: No personal/credential data leaves the approved Telegram channels.\n\n**Practical path forward**\n1. If the goal is **speed**, the weekly-improvement logs already recommend splitting the 150 s+ pipelines into parallel sub-pipelines or caching research results [_naxion/weekly-improvements/2026-12-09.md:3].\n2. If the goal is **a one-off combined digest**, request an Approval for a custom template that aggregates the four sources into a single card — but it will still count as an extra edition unless the breaking-news threshold is met.\n3. For **observability**, add the health-check alert for 0-duration tasks and a watchdog timeout (≤30 min) on long runners before attempting any parallel burst [_naxion/weekly-improvements/2026-12-09.md:3][_naxion/weekly-improvements/2026-12-06.md:15].\n\n**Bottom line**: The system can run them in parallel technically, but policy and reliability data say **don't do it ad-hoc**. Fix the silent failures and step latency first, then propose a sanctioned combined template if the use case warrants it.",
        "sources": "[1] research.deep (query=\"Run world-ai-news, africa-ai-news, africa-tech-alerts, afric\")\nBased on the vault evidence, here's what the system knows about running these four pipelines in parallel:\n\n**Template & scheduling reality**\n- All four are distinct scheduled templates: `world-ai-news` (09:00), `africa-ai-news` (08:00), `africa-tech-alerts`, and `africa-intelligence-brief` each have their own cron schedules and configured Telegram destinations [_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3].\n- The **news-editorial-standards** policy binds each edition to its fixed daily slot and destination — \"no extra editions, no duplicate posts within 7 days.\" A manual parallel run would produce off-schedule editions, which the policy forbids unless the breaking-news gate is met (and even then, only as drafts).\n\n**Performance & reliability signals**\n- Pipeline steps dominate latency: 24 runs/day averaging 47–86 s each; `africa-ai-news` has hit 530 s, `africa-tech-alerts` 3.8 ks [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n- `peer.review` fails 100 % (3/3 runs) inside `general-task`; `evening-recap` has produced zero output on multiple days — silent failures that a parallel burst would amplify.\n- Previous `general-task` runs have stalled (SIGINT after 4.5 h, 0 s \"stuck\" tasks) [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n\n**Governance guardrails**\n- **ai-automation-acceptable-use**: Agents (including this one) cannot trigg",
        "grounded": true,
        "context": "Acting persona: Naxie — judge persona_fit and prompt_alignment against this role's expected tone, structure, and what the request asked this role to deliver."
      },
      "rationale": "auto-injected: score factuality, citation coverage, persona fit (evidence-aware)",
      "label": "Quality-checking the draft"
    },
    {
      "tool": "security.scan",
      "args": {
        "content": "Based on the vault evidence, here's what the system knows about running these four pipelines in parallel:\n\n**Template & scheduling reality**\n- All four are distinct scheduled templates: `world-ai-news` (09:00), `africa-ai-news` (08:00), `africa-tech-alerts`, and `africa-intelligence-brief` each have their own cron schedules and configured Telegram destinations [_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3].\n- The **news-editorial-standards** policy binds each edition to its fixed daily slot and destination — \"no extra editions, no duplicate posts within 7 days.\" A manual parallel run would produce off-schedule editions, which the policy forbids unless the breaking-news gate is met (and even then, only as drafts).\n\n**Performance & reliability signals**\n- Pipeline steps dominate latency: 24 runs/day averaging 47–86 s each; `africa-ai-news` has hit 530 s, `africa-tech-alerts` 3.8 ks [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n- `peer.review` fails 100 % (3/3 runs) inside `general-task`; `evening-recap` has produced zero output on multiple days — silent failures that a parallel burst would amplify.\n- Previous `general-task` runs have stalled (SIGINT after 4.5 h, 0 s \"stuck\" tasks) [_naxion/weekly-improvements/2026-11-29.md:15][_naxion/weekly-improvements/2026-12-06.md:15].\n\n**Governance guardrails**\n- **ai-automation-acceptable-use**: Agents (including this one) cannot trigger posts or external sends without a recorded Approval. The scheduler owns the approved daily runs; a one-off parallel invocation needs fresh human approval.\n- **information-security-handling**: No personal/credential data leaves the approved Telegram channels.\n\n**Practical path forward**\n1. If the goal is **speed**, the weekly-improvement logs already recommend splitting the 150 s+ pipelines into parallel sub-pipelines or caching research results [_naxion/weekly-improvements/2026-12-09.md:3].\n2. If the goal is **a one-off combined digest**, request an Approval for a custom template that aggregates the four sources into a single card — but it will still count as an extra edition unless the breaking-news threshold is met.\n3. For **observability**, add the health-check alert for 0-duration tasks and a watchdog timeout (≤30 min) on long runners before attempting any parallel burst [_naxion/weekly-improvements/2026-12-09.md:3][_naxion/weekly-improvements/2026-12-06.md:15].\n\n**Bottom line**: The system can run them in parallel technically, but policy and reliability data say **don't do it ad-hoc**. Fix the silent failures and step latency first, then propose a sanctioned combined template if the use case warrants it.",
        "kind": "note"
      },
      "rationale": "auto-injected: scan answer for secrets, dodgy URLs",
      "label": "Security-scanning the note"
    }
  ],
  "summary": "Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel",
  "waves": [
    [
      0
    ],
    [
      1,
      2
    ]
  ]
}
```
