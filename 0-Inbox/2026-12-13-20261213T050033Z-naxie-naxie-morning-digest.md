---
personaId: "naxie"
taskId: "naxie-morning-digest"
completedAt: "2026-12-13T05:00:33.665Z"
runId: "438acc56-d3ee-47b7-ae3b-5f7638afbc6c"
---

# Morning digest + inbox triage

Completed by naxie.

Naxie · Naxie

# ☀️ Morning Digest — 2026-12-13

## 📅 Calendar
**No calendar source configured** — set `NAXION_CALENDAR_ICAL_URL` in `.env` (Google Calendar secret iCal or Outlook publish link) to surface today's events [4].

## 📥 Inbox Triage
**Email not configured** — set `NAXION_EMAIL_USER` + `NAXION_EMAIL_APP_PASSWORD` in `.env` or add an account in `email-accounts.json` [1].  
Triage engine returned empty buckets [2]:
- **Act now**: 0
- **Read later**: 0
- **FYI**: 0

## ⏳ Pending Approvals (Org-wide)
**5 items** awaiting sign-off [3] — all titled "Anything else (ad-hoc task)" with no persona attribution, suggesting orphaned or misrouted queue items:
| Age | Started (UTC) | ID |
|-----|---------------|----|
| 30 min | 2026-12-13 04:30 | 61f39562… |
| 21 hrs | 2026-12-12 08:00 | 39264791… |
| 22 hrs | 2026-12-12 07:00 | 23e65ae5… |
| 23 hrs | 2026-12-12 06:00 | 6fa78846… |
| 24.5 hrs | 2026-12-12 04:30 | 25b6dcd1… |

**Action**: Review the four older items — they may be stale `general-task` runs that never emitted a terminal status (matches the reflection pattern of "insights:general-task" tasks stuck at 0s duration).

## 🎯 Top 3 Priorities
1. **Wire email + calendar** — unblocks daily triage and scheduling; 5-min config in `.env`.
2. **Clear approval backlog** — open the 4 items >20h old; decide approve/reject/skip so the queue doesn't accumulate.
3. **Audit `general-task` template** — reflections show repeated 0-duration "insights:general-task" runs; add explicit success/failure emission or a timeout watchdog.

---

**Next step**: I can open the approval detail view for any of the 5 items, or you can share the iCal URL / email credentials and I'll refresh the digest.
