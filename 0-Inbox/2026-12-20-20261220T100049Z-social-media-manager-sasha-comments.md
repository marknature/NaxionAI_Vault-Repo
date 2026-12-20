---
personaId: "social-media-manager"
taskId: "sasha-comments"
completedAt: "2026-12-20T10:00:49.662Z"
runId: "61259f21-893e-4241-b6b4-36b7c0ecbe2c"
---

# Comment monitoring

Completed by social-media-manager.

Naxie · Sasha

**Solution Overview**
1. **Collect mentions** – Use a social‑listening API (e.g., Brandwatch, Mention, Sprout Social) or set up webhooks for each platform (Twitter, Instagram, Reddit, Facebook). Pull new posts/comments into a central database every few minutes.
2. **Identify actionable items** – Apply a rule‑based filter:
   • Contains question marks, direct address ("@yourbrand"), or keywords like "help", "issue", "bug" → flag as **needs reply**.
   • Sentiment score < ‑0.3 (negative) and mentions brand name → also flag.
   Use a lightweight NLP model (e.g., OpenAI’s sentiment endpoint) to score each mention.
3. **Summarise sentiment** – Aggregate daily/weekly:
   • % positive, neutral, negative.
   • Top topics (extract nouns via keyword extraction).
   • Highlight spikes (e.g., sudden rise in negative mentions).
4. **Dashboard & alerts** – Show a table of flagged items with links, priority, and sentiment score. Send Slack/Email alerts for high‑priority (negative + question) items.
5. **Reply workflow** – Assign flagged items to team members; after reply, mark as resolved to remove from the queue.

**Tools you can use**
- **APIs**: Twitter API v2, Instagram Graph API, Reddit API, Facebook Graph API.
- **Aggregation**: Zapier/Integromat or custom Python script (requests → PostgreSQL).
- **NLP**: OpenAI’s `text‑sentiment‑3‑large` or HuggingFace `distilbert-base-uncased-finetuned-sst-2`.
- **Dashboard**: Retool, Metabase, or a simple Google Sheet with Apps Script.

This workflow continuously monitors mentions across accounts, flags those requiring a response, and provides sentiment summaries for quick insight.
