---
type: template
title: Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz)
slug: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz
created: 2026-12-16T06:38:58.848Z
templateId: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz
role: Custom
originTask: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxprf5zz)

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
        "answer": "I cannot execute these pipeline runs. The **AI & Automation Acceptable-Use Policy** prohibits agents from sending messages to external parties, publishing, or broadcasting content anywhere public without explicit human approval recorded in the Approvals queue. The news pipelines (`world-ai-news`, `africa-ai-news`, `africa-tech-alerts`, `africa-intelligence-brief`) are automated schedules pre-approved **only** for their configured destinations and templates at their scheduled times (Africa 8:00, World 9:00 per the **News Editorial Standards Policy**). A manual/parallel run outside those schedules would require fresh approval.\n\nWhat I can do:\n- Inspect the template definitions in the vault (the 8 research templates you listed) to confirm their structure.\n- Prepare draft cards or research summaries that stay inside the system (no external posting).\n- Help you file an approval request for a one-off run if that’s what you need.\n\nWould you like me to examine one of those template files, or help draft an approval request?",
        "sources": "[1] research.deep (query=\"Run world-ai-news, africa-ai-news, africa-tech-alerts, afric\")\nI cannot execute these pipeline runs. The **AI & Automation Acceptable-Use Policy** prohibits agents from sending messages to external parties, publishing, or broadcasting content anywhere public without explicit human approval recorded in the Approvals queue. The news pipelines (`world-ai-news`, `africa-ai-news`, `africa-tech-alerts`, `africa-intelligence-brief`) are automated schedules pre-approved **only** for their configured destinations and templates at their scheduled times (Africa 8:00, World 9:00 per the **News Editorial Standards Policy**). A manual/parallel run outside those schedules would require fresh approval.\n\nWhat I can do:\n- Inspect the template definitions in the vault (the 8 research templates you listed) to confirm their structure.\n- Prepare draft cards or research summaries that stay inside the system (no external posting).\n- Help you file an approval request for a one-off run if that’s what you need.\n\nWould you like me to examine one of those template files, or help draft an approval request?",
        "grounded": true,
        "context": "Acting persona: Naxie — judge persona_fit and prompt_alignment against this role's expected tone, structure, and what the request asked this role to deliver."
      },
      "rationale": "auto-injected: score factuality, citation coverage, persona fit (evidence-aware)",
      "label": "Quality-checking the draft"
    },
    {
      "tool": "security.scan",
      "args": {
        "content": "I cannot execute these pipeline runs. The **AI & Automation Acceptable-Use Policy** prohibits agents from sending messages to external parties, publishing, or broadcasting content anywhere public without explicit human approval recorded in the Approvals queue. The news pipelines (`world-ai-news`, `africa-ai-news`, `africa-tech-alerts`, `africa-intelligence-brief`) are automated schedules pre-approved **only** for their configured destinations and templates at their scheduled times (Africa 8:00, World 9:00 per the **News Editorial Standards Policy**). A manual/parallel run outside those schedules would require fresh approval.\n\nWhat I can do:\n- Inspect the template definitions in the vault (the 8 research templates you listed) to confirm their structure.\n- Prepare draft cards or research summaries that stay inside the system (no external posting).\n- Help you file an approval request for a one-off run if that’s what you need.\n\nWould you like me to examine one of those template files, or help draft an approval request?",
        "kind": "note"
      },
      "rationale": "auto-injected: scan answer for secrets, dodgy URLs",
      "label": "Security-scanning the note"
    },
    {
      "tool": "peer.review",
      "args": {
        "task": "Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel",
        "answer": "I cannot execute these pipeline runs. The **AI & Automation Acceptable-Use Policy** prohibits agents from sending messages to external parties, publishing, or broadcasting content anywhere public without explicit human approval recorded in the Approvals queue. The news pipelines (`world-ai-news`, `africa-ai-news`, `africa-tech-alerts`, `africa-intelligence-brief`) are automated schedules pre-approved **only** for their configured destinations and templates at their scheduled times (Africa 8:00, World 9:00 per the **News Editorial Standards Policy**). A manual/parallel run outside those schedules would require fresh approval.\n\nWhat I can do:\n- Inspect the template definitions in the vault (the 8 research templates you listed) to confirm their structure.\n- Prepare draft cards or research summaries that stay inside the system (no external posting).\n- Help you file an approval request for a one-off run if that’s what you need.\n\nWould you like me to examine one of those template files, or help draft an approval request?"
      },
      "rationale": "auto-injected: quality score=0.41 (pass=false) — peer review for a second opinion",
      "label": "Asking a peer to review the draft"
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
    ],
    [
      3
    ]
  ]
}
```
