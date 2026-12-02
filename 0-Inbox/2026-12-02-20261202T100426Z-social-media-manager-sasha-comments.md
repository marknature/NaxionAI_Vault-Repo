---
personaId: "social-media-manager"
taskId: "sasha-comments"
completedAt: "2026-12-02T10:04:26.699Z"
runId: "0757d2ca-4f79-426d-939e-8d165264b000"
---

# Comment monitoring

Completed by social-media-manager.

Naxie · Sasha

## 📊 Social Monitoring Status — Blocked by Governance

**Task:** Monitor mentions/comments across accounts (personal + Variety & Co), flag replies needed, summarise sentiment.  
**Lane:** ✅ In lane — this is core Social Lead work.

---

### ⛔ Why the monitoring didn't run

| Blocker | Policy | Detail |
|---------|--------|--------|
| **No external API approval** | `ai-automation-acceptable-use` §1 | Agents must never access external services (social media APIs) without explicit human approval recorded in the Approvals queue. No approval exists for this run. |
| **No credential access** | `information-security-handling` §1 | Platform tokens live only in the Integrations store/env — not in prompts, vault, or chat. I have no way to authenticate. |
| **State-changing implication** | `ai-automation-acceptable-use` §1–2 | "Flag what needs a reply" implies a follow-up action (queueing for human response), which is a state change requiring approval. |

The vault confirms this exact task has been requested **8 times (Nov 23 – Dec 1)** as a recurring daily job [1], but each run hits the same governance wall.

---

### 🔧 What would unblock it

1. **Record an approval** in the Approvals queue specifying:
   - Target accounts & platforms (e.g. `@varietyco` on X/LinkedIn/Threads, personal handle on X/LinkedIn)
   - Scope: **read-only monitoring** vs. **read + queue replies**
   - Destination for flagged items (Slack, email, vault note, Approvals queue)
   - Frequency (daily at 08:00? on demand?)

2. **Ensure integrations are configured** for each platform in the Integrations store (X API, LinkedIn API, Threads via SociaVault, etc.).

3. **Re-run the task** — once approved, I can:
   - Pull mentions/comments via platform APIs
   - Score sentiment (positive / neutral / negative buckets)
   - Flag urgent/reputational items (complaints, questions, praise worth amplifying)
   - Deliver a concise daily card per account

---

### 📋 Skeleton output (what the card would look like once unblocked)

| Account | Platform | Mentions (24h) | Sentiment | Flagged for Reply |
|---------|----------|----------------|-----------|-------------------|
| `@varietyco` | X | 12 | 🟢 8 / 🟡 3 / 🔴 1 | 1 (warranty question) |
| `@varietyco` | LinkedIn | 5 | 🟢 4 / 🟡 1 | 0 |
| Personal | X | 8 | 🟢 5 / 🟡 2 / 🔴 1 | 1 (collab inquiry) |
| Personal | LinkedIn | 3 | 🟢 3 | 0 |

**Top flagged item** → *Variety & Co X mention: "Screen replacement quote for iPhone 14 Pro?" — needs pricing reply within 2h.*

---

### ✅ Next step for you

Create the approval (one-liner is fine) and I'll run the next scheduled cycle. Until then, the daily vault entries will keep accumulating with no output.

_Assumed: you want both personal and Variety & Co accounts monitored; platforms are X, LinkedIn, Threads (via SociaVault). Adjust in the approval if different._
