# Lessons learned from daily reflections

Auto-generated from `_naxion/reflections/*.md`. Each daily reflection's *What went wrong* and *What to try next* bullets land here. The governance loader prepends this file to every agent system prompt, so yesterday's findings become today's hard rules.

**Rule for the agent reading this:** treat every bullet under *Went wrong* as a known failure mode to avoid this turn. Treat every bullet under *Try next* as a preferred next-step pattern for similar tasks.

---

## 2026-12-01

### Went wrong
- Pipeline latency highly variable: 7 runs > 100s, one at 813s (events-competition-scan), avg 122.5s
- 3 `insights:general-task` tasks recorded no outcome (0 ok, 0 failed, avg 0s) — likely no-ops or missing result capture

### Try next
- Enable employee tracking or peer delegation if multi-agent workflows are intended
- Profile pipeline steps in events-competition-scan (813s) and world-ai-news (185s) — consider caching or parallelizing external fetches
- Investigate `general-task` template: add result capture or retire if unused

## 2026-11-30

### Went wrong
- 2 `insights:general-task` tasks recorded 0 ok, 0 failed, 0 rejected — completed without a terminal status (likely stuck or misreported)
- `deadline-reminders` and `general-task` both show 0s avg duration; for `deadline-reminders` this may be correct (local lookup), but `general-task` at 0s across 2 runs suggests the work was skipped

### Try next
- Investigate the 2 `general-task` runs: add explicit success/failure emission or a timeout watchdog so they don't silently disappear
- Profile `evening-recap` pipeline stages — 344s suggests sequential external calls; consider parallelizing fetches or caching yesterday's digest
- Verify `deadline-reminders` 0s duration is intentional (local calendar read) vs. a no-op; add a minimal latency log line to confirm work executed
- Enable employee/peer telemetry if multi-agent runs are expected — current data shows pure solo execution

## 2026-11-29

### Went wrong
- Despite step failures, all 3 `general-task` jobs reported overall success (pipeline continued past failed reviews)
- `peer.review` tool failed 3/3 runs (100% failure rate) — all within `general-task` template jobs

### Try next
- Evaluate `brief-writing` skill picker — only 1 run with weak keyword match (score 15); may need better training examples or retirement
- Add explicit failure handling: jobs should not report success when `peer.review` fails
- Investigate `general-task` pipeline structure: 4.8k avg duration suggests serial research/quality loops; consider parallelizing `research.deep` calls
- Fix or replace `peer.review` — it's the only failing component and blocks quality gate intent

## 2026-11-28

### Went wrong
- Pipeline steps dominate latency: avg 52.8s, with 8 steps exceeding 86s (max 193s on job 58c4f127)
- weekly-rollup and weekly-improvement templates avg 0s — verify they're not no-ops
- Four flow templates (d4c91b1b, 600922c4, 92ec7efd, a69f8e09) avg 0–0.1s — confirm actual work occurs

### Try next
- Profile pipeline internals on job 58c4f127 (3 steps >130s) — identify bottleneck stage
- Add instrumentation to weekly-rollup and weekly-improvement to confirm output generation
- Audit the four near-instant flows for missing side effects (logs, artifacts, notifications)
- Evaluate caching for repeated Africa news scans (3 runs covering similar sources)

## 2026-11-27

### Went wrong
- "pipeline" steps took an average of 47.1 seconds per run.
- "africa-ai-news" task failed once, taking 530.3 seconds.

### Try next
- Optimize or retry "pipeline" steps to ensure they are not unnecessary.
- Investigate why "africa-ai-news" task is failing.

## 2026-11-26

### Went wrong
- Nothing failed. No errors recorded.

### Try next
- Investigate `general-task` 4.5h run: check logs for stuck steps, external API timeouts, or intentional long-running work. Add a timeout guard if it should be faster.
- Consider parallelizing the 7 news/briefing scans (currently sequential pipeline steps totaling ~12-15 min) to cut wall-clock time.
- Add `deadline-reminders` (0.3s) to a lighter schedule or batch with other quick tasks — negligible cost but adds noise to daily count.

## 2026-11-25

### Went wrong
- Nothing failed. No errors, rejections, or tool failures recorded.

### Try next
- Evaluate whether africa-ai-news (175s) and africa-tech-alerts (120s) share upstream fetches — deduplicate if so
- Add a lightweight telemetry step to each pipeline stage (timestamp + stage name) to make slow-step attribution automatic instead of manual correlation
- Consider splitting world-ai-news into regional sub-tasks (e.g., americas-ai-news, europe-ai-news) to parallelize and reduce wall-clock time
- Profile world-ai-news pipeline steps: identify which of its ~3-4 pipeline stages consume the 322s (vs 120-175s for similar news templates)

## 2026-11-24

### Went wrong
- 1 failure: insights:general-task aborted after 8075s with "server received SIGINT" — likely host restart or OOM kill during a long-running job

### Try next
- Add a watchdog/timeout on general-task (e.g., max 30min) so SIGINT doesn't leave a 2h zombie
- Consider splitting world-ai-news and daily-briefing into parallel sub-pipelines to cut the 185s/132s pipeline serial chains
- Enable auto-retry (max 1) for operations templates to absorb transient host restarts
- Log employee/persona attribution if multi-agent routing is intended — currently invisible

## 2026-11-23

### Went wrong
- No employees recorded on the clock; all work appears to be template-driven only
- One `general-task` (insights:general-task) ran for 7.2 hours (25,878s) — extreme outlier vs next slowest at 192s

### Try next
- Enable employee tracking if human-in-the-loop work is expected but not showing up
- Consider splitting long-running pipeline chains into smaller steps or async jobs to improve observability
- Add timeout/guardrails to `general-task` template (e.g., max 30min) to prevent runaway runs
- Investigate the 7.2h `general-task` — check if it hung on an LLM call, looped, or processed an unexpectedly large payload

## 2026-11-22

### Went wrong
- One "evening-recap" task was aborted.

### Try next
- Optimize the "evening-recap" task to reduce its average duration.
- Investigate why the "evening-recap" task is aborting.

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
- Investigate why daily-briefing is consistently slow.
- Optimize the pipeline to reduce its average duration.

## 2026-11-18

### Went wrong
- No issues reported.

### Try next
- Investigate the slow jobs 70d7508c and c057cae4 to ensure they are not causing delays.
- Consider optimizing the pipeline job 6144bb5a, which is consistently slow.

## 2026-11-17

### Went wrong
- Peer.review step failed once, all other steps succeeded.

### Try next
- Monitor and potentially reduce idle time during pipeline jobs.
- Investigate and optimize the Peer.review step.

## 2026-11-16

### Try next
- Investigate why the "africa-ai-news" task is taking so long and optimize its performance.
- Consider reducing the frequency or scope of the "pipeline" task to ensure it doesn't run unnecessarily.

## 2026-11-15

### Went wrong
- `events-competition-scan` averaged 609.5s over 1 run(s) — over the 600s perf budget.
- `board:md-weekly` averaged 1637.6s over 1 run(s) — over the 600s perf budget.

### Try next
- Split `board:md-weekly` into parallel sub-agents or trim its heaviest steps — it is the fleet bottleneck at ~27 min/run.

## 2026-11-14

### Went wrong
- "tool:peer.review step failed 1/1 runs" — 1x (templates: general-task)

### Try next
- Ensure peer reviews are scheduled and run regularly.
- Investigate why "pipeline" and "security.scan" are running very quickly, especially if they are not expected to be synchronous.

## 2026-11-13

### Went wrong
- No issues detected.

### Try next
- Consider reducing the frequency or disabling the "peer.review" tool if it is not providing value.
- Optimize the "pipeline" tool to reduce its average duration.
- Investigate why the "security.scan" tool is consistently zero duration.

## 2026-11-12

### Try next
- Investigate why the peer review tool failed once.
- Optimize the evening-recap task to reduce its average duration.
- Consider running the peer review tool more frequently to ensure it doesn't fail again.

## 2026-11-11

### Try next
- Consider using a different template or tool for the tasks that are taking the most time.
- Optimize the longest tasks to reduce their duration.
- Investigate why some tasks are taking so long, especially the ones lasting over 1000 seconds.

## 2026-11-10

### Went wrong
- 1 instance of "aborted: server received SIGINT" in template "general-task".

### Try next
- Investigate why "general-task" is failing.
- Consider optimizing pipeline jobs to reduce their average duration.

## 2026-11-09

### Went wrong
- No failures reported.

### Try next
- Investigate why "research.deep" and "pipeline" steps are consistently slow.
- Optimize "peer.review" and "integration.gmail.read" templates.

## 2026-11-08

### Try next
- Investigate why job cdc6e34a is consistently taking a long time.
- Consider optimizing or parallelizing the pipeline job to reduce its duration.

## 2026-11-07

### Went wrong
- Nothing went wrong.

### Try next
- Audit the `weekly-rollup` and `weekly-improvement` templates to ensure they are actually performing work, as 0s duration suggests they may be returning cached or empty results.
- Investigate the `evening-recap` pipeline to see if the 163s duration is due to a large data window or a bottleneck in the prompt.

## 2026-11-06

### Went wrong
- `events-competition-scan` experienced extreme latency, taking 18,279.2s (approx. 5 hours) to complete.

### Try next
- Investigate the `events-competition-scan` template to identify why it requires 5+ hours to run.
- Implement a timeout or pagination limit on the competition scan tool to prevent pipeline hangs.
- Review the `todo-brief` and `evening-recap` templates; avg durations of 0s and 0.2s suggest they may be returning cached or empty results.

## 2026-11-05

### Try next
- Consolidate `africa-ai-news` and `africa-tech-alerts` into a single persona/template to reduce redundant pipeline calls.
- Analyze the 36s pipeline spikes in job `e6494dcd` to see if a specific news source is causing latency.

## 2026-11-04

### Try next
- Since the current fleet is operating at 100% success with low volume, increase the frequency of `innovation-scan` to capture more data.
- Introduce a peer-review delegation step for `africa-ai-news` to test system resilience under load.

## 2026-11-03

### Try next
- No changes are necessary as all tasks completed successfully and efficiently.

## 2026-11-02

### Went wrong
- No failures recorded.

### Try next
- Investigate job `00fb4a82` (africa-tech-alerts) to determine why its pipeline steps are taking 31-39s, significantly higher than the 14.8s average.
- Review the 0s duration flows to ensure they are performing intended logic and not skipping necessary steps.
