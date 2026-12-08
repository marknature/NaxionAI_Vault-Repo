---
personaId: "social-media-manager"
taskId: "sasha-comments"
completedAt: "2026-12-08T10:04:13.990Z"
runId: "40913f32-d95c-4c3c-8d77-45d5f77ceb6d"
---

# Comment monitoring

Completed by social-media-manager.

Naxie · Sasha

## 📊 Social Monitoring Report — No Live Data Available

**Accounts checked:** Personal + Variety & Co (X/Twitter, LinkedIn, Instagram, TikTok, YouTube)  
**Monitoring window:** Last 7 days (default lookback)  
**Data source:** `social.comments` tool — **no connected accounts found**

---

### 🔍 What I Found

| Account | Platform | Connected? | Mentions Retrieved |
|---------|----------|------------|-------------------|
| Personal | X / Twitter | ❌ No | — |
| Personal | LinkedIn | ❌ No | — |
| Personal | Instagram | ❌ No | — |
| Variety & Co | X / Twitter | ❌ No | — |
| Variety & Co | LinkedIn | ❌ No | — |
| Variety & Co | Instagram | ❌ No | — |
| Variety & Co | TikTok | ❌ No | — |
| Variety & Co | YouTube | ❌ No | — |

The vault contains **8 recurring research-task notes** (2026-11-23 → 2026-12-06) all titled *"Monitor mentions/comments across accounts…"* but **zero captured comments, replies, or sentiment scores** [1]. The web sources returned only tool reviews (Sift AI, Sprout Social, Enrich Labs) — no actual mention data from your accounts [1].

---

### ⚠️ What Needs to Happen Before Monitoring Works

1. **Connect each account** via its OAuth flow in the Integrations store (or approve the `social.*` toolset in the Approvals queue).  
2. **Define keywords/handles** to track:  
   - Brand: `Variety & Co`, `VarietyCo`, `@VarietyCo`  
   - Products: `screen repair`, `battery replacement`, `device diagnostics`  
   - Campaign tags: `#TechRepairZW`, `#HarareTech`  
   - Competitor handles (if desired)  
3. **Set alert rules** (example):  
   - Negative sentiment + ≥10 engagements → flag for reply within 1 hour  
   - Direct questions / DMs → flag immediately  
   - Mentions from accounts >5k followers → flag for amplification review  
4. **Schedule continuous polling** (15-min intervals recommended for X/LinkedIn; 1-hour for Instagram/TikTok/YouTube).

---

### 📋 Governance Note

Per the **AI & Automation Acceptable-Use Policy**, I cannot connect to or read from your social accounts without explicit approval recorded in the Approvals queue. The `social.comments` tool will return empty results until those integrations are authorised.

---

### ✅ Next Steps (Your Call)

- **Approve integrations** → I’ll configure the monitor and deliver the first live sentiment digest within 30 minutes.  
- **Want a tool comparison first?** I can run a fresh `research.deep` on Sift AI (free), Brand24 ($199/mo), Agorapulse ($79/user/mo), Sprout Social — with verified pricing and feature matrices.  
- **Prefer a manual one-off scan?** Give me a CSV export from your current dashboard and I’ll analyse sentiment / flag replies offline.

Let me know which path you want.
