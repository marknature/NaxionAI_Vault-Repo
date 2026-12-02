---
title: "Research: Monitor mentions/comments across accounts; flag what needs a reply; summarise sentiment"
created: 2026-12-02
source: naxie-research
validator: strict
sources_kept: 2
sources_dropped: 1
---

# Research: Monitor mentions/comments across accounts; flag what needs a reply; summarise sentiment

Based on the vault notes and web sources, this is a **recurring daily research task** (8 entries Nov 23–Dec 1) to monitor mentions/comments across accounts, flag replies needed, and summarize sentiment. However, **I cannot execute this monitoring** under current governance.

**Why I can't run it:**
- **ai-automation-acceptable-use** §1: Agents must never access external services (social media APIs) or send messages without explicit human approval recorded in the Approvals queue. No approval is present.
- **information-security-handling** §1: Credentials/tokens for social platforms live only in the Integrations store or env — not in prompts, vault notes, or chat. I have no access to them.
- The task implies state-changing actions (flagging for reply), which require approval per §1 and §2.

**What the evidence shows about *how* it could be done:**
- **SociaVault API** [1] provides Threads search (`/v1/scrape/threads/search`) for brand/product/competitor/keyword mentions, returning posts with author, text, likes, replies, reposts. Cost: 1 credit/search. Includes Python/JS examples for sentiment scoring via keyword lists (positive/negative/neutral buckets).
- **GloriaMundo** [2] lists a "Brand Mention Sentiment Tracker" use case under Research & Analysis, suggesting a template/workflow for cross-platform tracking.

**Recommended next step (per governance):**
1. Record an approval in the Approvals queue specifying: target accounts/platforms, scope (read-only vs. reply), destination for flags, and retention period.
2. Configure credentials in the Integrations store (not in code/vault).
3. Use a scheduled template (e.g., `general-task` or a dedicated flow) that calls the approved APIs, applies sentiment logic, and writes flags to a vault note or internal dashboard — **not** posting externally.

**Current status:** The daily vault notes exist but contain no results — they appear to be placeholder tasks awaiting the approved pipeline.

## Web sources
1. [How to Monitor Brand Mentions on Threads Automatically | SociaVault](https://sociavault.com/blog/monitor-brand-mentions-threads-automatically) _(relevance 13, http)_
2. [Brand Mention Sentiment Tracker - GloriaMundo](https://usecases.gloriamundo.com/social-media-and-community/brand-mention-sentiment-tracker/) _(relevance 6, http)_

## Filtered sources _(1 dropped by validator)_
- ~~[https://www.reddit.com/r/sociallistening/comments/1po1ow6/has_anyone_here_used_a_tool_that_tracks_reddit/](https://www.reddit.com/r/sociallistening/comments/1po1ow6/has_anyone_here_used_a_tool_that_tracks_reddit/)~~ — thin-content (0 chars (min 200))

## Vault hits at time of research
- [[0-Inbox/202611251001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611271001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611261001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611291001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611231000-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611301001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202611241001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
- [[0-Inbox/202612011001-research-monitor-mentions-comments-across-accounts-flag-what-needs-a-.md]] (line 2)
