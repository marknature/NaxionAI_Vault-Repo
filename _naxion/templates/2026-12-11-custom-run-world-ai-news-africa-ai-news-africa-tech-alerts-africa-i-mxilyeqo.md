---
type: template
title: Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilyeqo)
slug: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilyeqo
created: 2026-12-11T06:31:35.794Z
templateId: custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilyeqo
role: Custom
originTask: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel
---

# Research: Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel (custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i-mxilyeqo)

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
        "answer": "I cannot execute pipeline tasks. I'm a research synthesiser — my role is to answer questions using supplied evidence, not to trigger workflows or post content.\n\n**What the evidence shows:**\n- Multiple vault templates and inbox notes exist for \"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel\" (7 files across `_naxion/templates/` and `0-Inbox/`) [vault:_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3], [vault:0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2]\n- The weekly improvement log notes pipeline latency issues and suggests parallelizing the Africa-focused news pipelines [vault:_naxion/weekly-improvements/2026-12-06.md:15]\n\n**Governance constraints:**\n- **news-editorial-standards**: Daily editions post once at scheduled times (Africa 08:00, World 09:00, SI 09:30). Manual runs require the breaking-news gate; the digest bypass only waives the threshold, not the quality bar.\n- **ai-automation-acceptable-use**: Agents never send external messages, publish, or post without explicit human approval in the Approvals queue. Scheduled digests are pre-approved only for their configured destination/template.\n\n**To run these:** use the scheduler/API (e.g., `POST /api/tasks/run` with the template names) or the approved manual trigger. I can't invoke them.",
        "sources": "[1] research.deep (query=\"Run world-ai-news, africa-ai-news, africa-tech-alerts, afric\")\nI cannot execute pipeline tasks. I'm a research synthesiser — my role is to answer questions using supplied evidence, not to trigger workflows or post content.\n\n**What the evidence shows:**\n- Multiple vault templates and inbox notes exist for \"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel\" (7 files across `_naxion/templates/` and `0-Inbox/`) [vault:_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3], [vault:0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2]\n- The weekly improvement log notes pipeline latency issues and suggests parallelizing the Africa-focused news pipelines [vault:_naxion/weekly-improvements/2026-12-06.md:15]\n\n**Governance constraints:**\n- **news-editorial-standards**: Daily editions post once at scheduled times (Africa 08:00, World 09:00, SI 09:30). Manual runs require the breaking-news gate; the digest bypass only waives the threshold, not the quality bar.\n- **ai-automation-acceptable-use**: Agents never send external messages, publish, or post without explicit human approval in the Approvals queue. Scheduled digests are pre-approved only for their configured destination/template.\n\n**To run these:** use the scheduler/API (e.g., `POST /api/tasks/run` with the template names) or the approved manual trigger. I can't invoke them.",
        "grounded": true,
        "context": "Acting persona: Naxie — judge persona_fit and prompt_alignment against this role's expected tone, structure, and what the request asked this role to deliver."
      },
      "rationale": "auto-injected: score factuality, citation coverage, persona fit (evidence-aware)",
      "label": "Quality-checking the draft"
    },
    {
      "tool": "security.scan",
      "args": {
        "content": "I cannot execute pipeline tasks. I'm a research synthesiser — my role is to answer questions using supplied evidence, not to trigger workflows or post content.\n\n**What the evidence shows:**\n- Multiple vault templates and inbox notes exist for \"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel\" (7 files across `_naxion/templates/` and `0-Inbox/`) [vault:_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3], [vault:0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2]\n- The weekly improvement log notes pipeline latency issues and suggests parallelizing the Africa-focused news pipelines [vault:_naxion/weekly-improvements/2026-12-06.md:15]\n\n**Governance constraints:**\n- **news-editorial-standards**: Daily editions post once at scheduled times (Africa 08:00, World 09:00, SI 09:30). Manual runs require the breaking-news gate; the digest bypass only waives the threshold, not the quality bar.\n- **ai-automation-acceptable-use**: Agents never send external messages, publish, or post without explicit human approval in the Approvals queue. Scheduled digests are pre-approved only for their configured destination/template.\n\n**To run these:** use the scheduler/API (e.g., `POST /api/tasks/run` with the template names) or the approved manual trigger. I can't invoke them.",
        "kind": "note"
      },
      "rationale": "auto-injected: scan answer for secrets, dodgy URLs",
      "label": "Security-scanning the note"
    },
    {
      "tool": "peer.review",
      "args": {
        "task": "Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel",
        "answer": "I cannot execute pipeline tasks. I'm a research synthesiser — my role is to answer questions using supplied evidence, not to trigger workflows or post content.\n\n**What the evidence shows:**\n- Multiple vault templates and inbox notes exist for \"Run world-ai-news, africa-ai-news, africa-tech-alerts, africa-intelligence-brief in parallel\" (7 files across `_naxion/templates/` and `0-Inbox/`) [vault:_naxion/templates/2026-12-11-custom-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:3], [vault:0-Inbox/202612110627-research-run-world-ai-news-africa-ai-news-africa-tech-alerts-africa-i.md:2]\n- The weekly improvement log notes pipeline latency issues and suggests parallelizing the Africa-focused news pipelines [vault:_naxion/weekly-improvements/2026-12-06.md:15]\n\n**Governance constraints:**\n- **news-editorial-standards**: Daily editions post once at scheduled times (Africa 08:00, World 09:00, SI 09:30). Manual runs require the breaking-news gate; the digest bypass only waives the threshold, not the quality bar.\n- **ai-automation-acceptable-use**: Agents never send external messages, publish, or post without explicit human approval in the Approvals queue. Scheduled digests are pre-approved only for their configured destination/template.\n\n**To run these:** use the scheduler/API (e.g., `POST /api/tasks/run` with the template names) or the approved manual trigger. I can't invoke them."
      },
      "rationale": "auto-injected: quality score=0.72 (pass=false) — peer review for a second opinion",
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
