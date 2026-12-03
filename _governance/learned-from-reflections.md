# Lessons learned from daily reflections

Auto-generated from `_naxion/reflections/*.md`. Each daily reflection's *What went wrong* and *What to try next* bullets land here. The governance loader prepends this file to every agent system prompt, so yesterday's findings become today's hard rules.

**Rule for the agent reading this:** treat every bullet under *Went wrong* as a known failure mode to avoid this turn. Treat every bullet under *Try next* as a preferred next-step pattern for similar tasks.

---

## 2026-12-02

### Went wrong
- No failures recorded, but 3 tasks never reached completion state
- 3 insights:general-task tasks show 0 ok, 0 failed, avg 0s — appear stuck/never started (25% of total tasks incomplete)

### Try next
- Consider parallelizing the three Africa-focused news pipelines (africa-ai-news, africa-tech-alerts, innovation-scan) if they share upstream sources
- Profile the slowest pipeline runs (africa-tech-alerts 166s, innovation-scan 159s) — identify bottleneck step (fetch? parse? LLM call?)
- Add a watchdog alert for tasks exceeding 5min at 0s duration (catches silent stalls)
- Investigate the 3 stuck insights:general-task tasks — check queue/dispatch logs for why they never started

## 2026-12-01

### Went wrong
- 3 `insights:general-task` tasks recorded no outcome (0 ok, 0 failed, avg 0s) — likely no-ops or missing result capture
- Pipeline latency highly variable: 7 runs > 100s, one at 813s (events-competition-scan), avg 122.5s

### Try next
- Investigate `general-task` template: add result capture or retire if unused
- Profile pipeline steps in events-competition-scan (813s) and world-ai-news (185s) — consider caching or parallelizing external fetches
- Enable employee tracking or peer delegation if multi-agent workflows are intended

## 2026-11-30

### Went wrong
- `deadline-reminders` and `general-task` both show 0s avg duration; for `deadline-reminders` this may be correct (local lookup), but `general-task` at 0s across 2 runs suggests the work was skipped
- 2 `insights:general-task` tasks recorded 0 ok, 0 failed, 0 rejected — completed without a terminal status (likely stuck or misreported)

### Try next
- Enable employee/peer telemetry if multi-agent runs are expected — current data shows pure solo execution
- Verify `deadline-reminders` 0s duration is intentional (local calendar read) vs. a no-op; add a minimal latency log line to confirm work executed
- Profile `evening-recap` pipeline stages — 344s suggests sequential external calls; consider parallelizing fetches or caching yesterday's digest
- Investigate the 2 `general-task` runs: add explicit success/failure emission or a timeout watchdog so they don't silently disappear

## 2026-11-29

### Went wrong
- `peer.review` tool failed 3/3 runs (100% failure rate) — all within `general-task` template jobs
- Despite step failures, all 3 `general-task` jobs reported overall success (pipeline continued past failed reviews)

### Try next
- Fix or replace `peer.review` — it's the only failing component and blocks quality gate intent
- Investigate `general-task` pipeline structure: 4.8k avg duration suggests serial research/quality loops; consider parallelizing `research.deep` calls
- Add explicit failure handling: jobs should not report success when `peer.review` fails
- Evaluate `brief-writing` skill picker — only 1 run with weak keyword match (score 15); may need better training examples or retirement

## 2026-11-28

### Went wrong
- Four flow templates (d4c91b1b, 600922c4, 92ec7efd, a69f8e09) avg 0–0.1s — confirm actual work occurs
- weekly-rollup and weekly-improvement templates avg 0s — verify they're not no-ops
- Pipeline steps dominate latency: avg 52.8s, with 8 steps exceeding 86s (max 193s on job 58c4f127)

### Try next
- Evaluate caching for repeated Africa news scans (3 runs covering similar sources)
- Audit the four near-instant flows for missing side effects (logs, artifacts, notifications)
- Add instrumentation to weekly-rollup and weekly-improvement to confirm output generation
- Profile pipeline internals on job 58c4f127 (3 steps >130s) — identify bottleneck stage

## 2026-11-27

### Went wrong
- "africa-ai-news" task failed once, taking 530.3 seconds.
- "pipeline" steps took an average of 47.1 seconds per run.

### Try next
- Investigate why "africa-ai-news" task is failing.
- Optimize or retry "pipeline" steps to ensure they are not unnecessary.

## 2026-11-26

### Went wrong
- Nothing failed. No errors recorded.

### Try next
- Add `deadline-reminders` (0.3s) to a lighter schedule or batch with other quick tasks — negligible cost but adds noise to daily count.
- Consider parallelizing the 7 news/briefing scans (currently sequential pipeline steps totaling ~12-15 min) to cut wall-clock time.
- Investigate `general-task` 4.5h run: check logs for stuck steps, external API timeouts, or intentional long-running work. Add a timeout guard if it should be faster.

## 2026-11-25

### Went wrong
- Nothing failed. No errors, rejections, or tool failures recorded.

### Try next
- Profile world-ai-news pipeline steps: identify which of its ~3-4 pipeline stages consume the 322s (vs 120-175s for similar news templates)
- Consider splitting world-ai-news into regional sub-tasks (e.g., americas-ai-news, europe-ai-news) to parallelize and reduce wall-clock time
- Add a lightweight telemetry step to each pipeline stage (timestamp + stage name) to make slow-step attribution automatic instead of manual correlation
- Evaluate whether africa-ai-news (175s) and africa-tech-alerts (120s) share upstream fetches — deduplicate if so

## 2026-11-24

### Went wrong
- 1 failure: insights:general-task aborted after 8075s with "server received SIGINT" — likely host restart or OOM kill during a long-running job

### Try next
- Log employee/persona attribution if multi-agent routing is intended — currently invisible
- Enable auto-retry (max 1) for operations templates to absorb transient host restarts
- Consider splitting world-ai-news and daily-briefing into parallel sub-pipelines to cut the 185s/132s pipeline serial chains
- Add a watchdog/timeout on general-task (e.g., max 30min) so SIGINT doesn't leave a 2h zombie

## 2026-11-23

### Went wrong
- One `general-task` (insights:general-task) ran for 7.2 hours (25,878s) — extreme outlier vs next slowest at 192s
- No employees recorded on the clock; all work appears to be template-driven only

### Try next
- Investigate the 7.2h `general-task` — check if it hung on an LLM call, looped, or processed an unexpectedly large payload
- Add timeout/guardrails to `general-task` template (e.g., max 30min) to prevent runaway runs
- Consider splitting long-running pipeline chains into smaller steps or async jobs to improve observability
- Enable employee tracking if human-in-the-loop work is expected but not showing up

## 2026-11-22

### Went wrong
- One "evening-recap" task was aborted.

### Try next
- Investigate why the "evening-recap" task is aborting.
- Optimize the "evening-recap" task to reduce its average duration.

## 2026-11-21

### Went wrong
- No tasks failed or were rejected.

### Try next
- No immediate changes are needed as all tasks succeeded and the job performance is within expected ranges.

## 2026-11-20

### Went wrong
- No failures, slow templates, or weak skill picks recorded — quiet night.

### Try next
- Re-run `POST /api/reflection/run` once the LLM backend is healthy to replace this deterministic digest with a full synthesis.

## 2026-11-19

### Went wrong
- No tasks failed.

### Try next
- Optimize the pipeline to reduce its average duration.
- Investigate why daily-briefing is consistently slow.

## 2026-11-18

### Went wrong
- No issues reported.

### Try next
- Consider optimizing the pipeline job 6144bb5a, which is consistently slow.
- Investigate the slow jobs 70d7508c and c057cae4 to ensure they are not causing delays.

## 2026-11-17

### Went wrong
- Peer.review step failed once, all other steps succeeded.

### Try next
- Investigate and optimize the Peer.review step.
- Monitor and potentially reduce idle time during pipeline jobs.

## 2026-11-16

### Try next
- Consider reducing the frequency or scope of the "pipeline" task to ensure it doesn't run unnecessarily.
- Investigate why the "africa-ai-news" task is taking so long and optimize its performance.

## 2026-11-15

### Went wrong
- `board:md-weekly` averaged 1637.6s over 1 run(s) — over the 600s perf budget.
- `events-competition-scan` averaged 609.5s over 1 run(s) — over the 600s perf budget.

### Try next
- Split `board:md-weekly` into parallel sub-agents or trim its heaviest steps — it is the fleet bottleneck at ~27 min/run.

## 2026-11-14

### Went wrong
- "tool:peer.review step failed 1/1 runs" — 1x (templates: general-task)

### Try next
- Investigate why "pipeline" and "security.scan" are running very quickly, especially if they are not expected to be synchronous.
- Ensure peer reviews are scheduled and run regularly.

## 2026-11-13

### Went wrong
- No issues detected.

### Try next
- Investigate why the "security.scan" tool is consistently zero duration.
- Optimize the "pipeline" tool to reduce its average duration.
- Consider reducing the frequency or disabling the "peer.review" tool if it is not providing value.

## 2026-11-12

### Try next
- Consider running the peer review tool more frequently to ensure it doesn't fail again.
- Optimize the evening-recap task to reduce its average duration.
- Investigate why the peer review tool failed once.

## 2026-11-11

### Try next
- Investigate why some tasks are taking so long, especially the ones lasting over 1000 seconds.
- Optimize the longest tasks to reduce their duration.
- Consider using a different template or tool for the tasks that are taking the most time.

## 2026-11-10

### Went wrong
- 1 instance of "aborted: server received SIGINT" in template "general-task".

### Try next
- Consider optimizing pipeline jobs to reduce their average duration.
- Investigate why "general-task" is failing.

## 2026-11-09

### Went wrong
- No failures reported.

### Try next
- Optimize "peer.review" and "integration.gmail.read" templates.
- Investigate why "research.deep" and "pipeline" steps are consistently slow.

## 2026-11-08

### Try next
- Consider optimizing or parallelizing the pipeline job to reduce its duration.
- Investigate why job cdc6e34a is consistently taking a long time.

## 2026-11-07

### Went wrong
- Nothing went wrong.

### Try next
- Investigate the `evening-recap` pipeline to see if the 163s duration is due to a large data window or a bottleneck in the prompt.
- Audit the `weekly-rollup` and `weekly-improvement` templates to ensure they are actually performing work, as 0s duration suggests they may be returning cached or empty results.

## 2026-11-06

### Went wrong
- `events-competition-scan` experienced extreme latency, taking 18,279.2s (approx. 5 hours) to complete.

### Try next
- Review the `todo-brief` and `evening-recap` templates; avg durations of 0s and 0.2s suggest they may be returning cached or empty results.
- Implement a timeout or pagination limit on the competition scan tool to prevent pipeline hangs.
- Investigate the `events-competition-scan` template to identify why it requires 5+ hours to run.

## 2026-11-05

### Try next
- Analyze the 36s pipeline spikes in job `e6494dcd` to see if a specific news source is causing latency.
- Consolidate `africa-ai-news` and `africa-tech-alerts` into a single persona/template to reduce redundant pipeline calls.

## 2026-11-04

### Try next
- Introduce a peer-review delegation step for `africa-ai-news` to test system resilience under load.
- Since the current fleet is operating at 100% success with low volume, increase the frequency of `innovation-scan` to capture more data.

## 2026-11-03

### Try next
- No changes are necessary as all tasks completed successfully and efficiently.
