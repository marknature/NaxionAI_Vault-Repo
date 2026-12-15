---
personaId: "social-media-manager"
taskId: "sasha-comments"
completedAt: "2026-12-12T10:02:13.752Z"
runId: "674a53af-93a2-4c98-b6c0-5dd0d80636aa"
---

# Comment monitoring

Completed by social-media-manager.

Naxie · Sasha

**Unable to complete — insufficient evidence**

The vault notes provided are **research task titles** (eight entries dated Nov 25 – Dec 9), not the actual mentions, comments, or sentiment data from your social accounts. No web sources survived validation.

To monitor mentions/comments, flag replies, and summarise sentiment I would need:
- Access to the account APIs/feeds (Twitter/X, LinkedIn, Instagram, etc.) or exported data
- The raw mention/comment text with timestamps and author handles
- Any existing sentiment labels or engagement metrics

**Next steps you can take**
1. Run the scheduled `social-monitoring` pipeline (if configured) to pull fresh data into the vault.
2. Export CSVs/JSON from each platform and drop them into `0-Inbox/` — I can then synthesize a reply-flagging + sentiment summary.
3. If a monitoring tool (Brandwatch, Sprout, Hootsuite, etc.) is already connected, point me at its output folder or API endpoint.

Without the raw conversation data, any “summary” would be fabricated — which the **Social Media & Publications Accuracy Policy** forbids.
