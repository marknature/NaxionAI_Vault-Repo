# Lessons learned from daily reflections

Auto-generated from `_naxion/reflections/*.md`. Each daily reflection's *What went wrong* and *What to try next* bullets land here. The governance loader prepends this file to every agent system prompt, so yesterday's findings become today's hard rules.

**Rule for the agent reading this:** treat every bullet under *Went wrong* as a known failure mode to avoid this turn. Treat every bullet under *Try next* as a preferred next-step pattern for similar tasks.

---

## 2026-12-20

### Went wrong
- Two tasks had unusually long runtimes: `world-ai-news` (342.5 s) and `general-task` (559.7 s).
- `deadline-reminders` reported an average duration of **0 s**, which is atypical for a task that usually involves I/O.

### Try next
- For the long‑running `world-ai-news` and `general-task`, consider breaking them into smaller sub‑tasks or using a more efficient data source.
- Add employee logging or peer attribution to capture who is running which tasks for better accountability.
- Profile the `pipeline` steps that take ~340 s and look for opportunities to parallelize or cache intermediate results.
- Audit the `deadline-reminders` template to ensure it isn’t skipping its intended work.

## 2026-12-19

### Went wrong
- No failures recorded.

### Try next
- Investigate the three ~128 s pipeline runs to identify bottlenecks (e.g., data size, external calls).
- Enable employee/peer attribution to track who initiates tasks and improve load balancing.
- Add a sanity check for templates with 0 s avg duration (`weekly-rollup`, `weekly-improvement`) to confirm they aren’t skipping expected work.

## 2026-12-17

### Went wrong
- No failures, slow templates, or weak skill picks recorded — quiet night.

### Try next
- Re-run `POST /api/reflection/run` once the LLM backend is healthy to replace this deterministic digest with a full synthesis.

## 2026-12-15

### Went wrong
- "tool:db.query step failed 1/1 runs" — 1x (templates: general-task)

### Try next
- Investigate why the "tool:db.query" is consistently failing.
- Optimize or replace the "tool:db.query" to improve reliability.

## 2026-12-14

### Went wrong
- Nothing failed. No errors, rejections, or delegations recorded.

### Try next
- Confirm the 0s tasks (deadline-reminders, flow:3cbeb595) are producing expected output — near-zero duration is fine for local logic but worth a quick sanity check.
- Evaluate whether africa-tech-alerts (254s) and events-competition-scan (70s) can share fetched data to reduce duplicate web calls.
- Add tool-level timing to the briefing template so future reflections show per-step duration, not just pipeline aggregate.
- Profile the daily-briefing pipeline: break down its stages to identify which step(s) consume the 53 minutes. Consider parallelizing independent fetches or caching stable sources.

## 2026-12-12

### Went wrong
- `weekly-rollup`, `weekly-improvement`, and `general-task` templates all show 0s average duration, suggesting they may be no-ops or skipping work
- 4 `insights:general-task` tasks recorded 0 ok, 0 failed, 0 rejected — they appear stuck or unaccounted for in success metrics

### Try next
- Consider splitting pipeline into named sub-steps for observability; 27 opaque "pipeline" runs hide which stage consumes the 69s average
- Add explicit success/failure tracking to `general-task` template so these 4 tasks don't fall into an unmeasured bucket
- Audit `weekly-rollup` and `weekly-improvement` templates — verify they're producing output; 0s duration suggests empty execution
- Investigate the 4 `insights:general-task` tasks: check logs to determine if they're pending, skipped, or silently failing

## 2026-12-11

### Went wrong
- 4 `insights:general-task` tasks recorded with 0 ok, 0 failed, avg 0s — neither succeeded nor failed; appears to be a tracking gap (tasks created but not executed or not attributed)

### Try next
- Investigate the 4 `insights:general-task` entries: check if they're orphaned queue items, misrouted delegations, or a metrics collection bug
- Add a guard to mark tasks as "skipped" or "no-op" with a reason when duration ≈ 0s for non-trivial templates
- Consider consolidating the 12 single-run operational templates into a parameterized daily-operations pipeline to reduce template sprawl

## 2026-12-10

### Went wrong
- Skill picker weak on `brief-writing`: avg score 15 (keyword-only) over 1 run(s).
- Skill picker weak on `one-on-one-prep`: avg score 15 (keyword-only) over 1 run(s).
- `innovation-scan` averaged 723.3s over 1 run(s) — over the 600s perf budget.
- `africa-ai-news` averaged 846.6s over 1 run(s) — over the 600s perf budget.
- `events-competition-scan` averaged 920.9s over 1 run(s) — over the 600s perf budget.
- `daily-briefing` averaged 940.5s over 1 run(s) — over the 600s perf budget.
- `general-task` averaged 3178.6s over 3 run(s) — over the 600s perf budget.
- "tool:db.query step failed 1/1 runs" — 1x (templates: general-task).

### Try next
- Enrich the `one-on-one-prep` skill metadata (intent phrases) so the picker stops matching on keywords alone.
- Investigate tool `db.query`: 1/1 step runs failed — check its error output before the next scheduled run.
- Split `general-task` into parallel sub-agents or trim its heaviest steps — it is the fleet bottleneck at ~53 min/run.

## 2026-12-09

### Went wrong
- Nothing failed. No errors recorded across any task kind or tool.

### Try next
- Investigate africa-tech-alerts pipeline (233s) — verify if the 232s+ steps are necessary or can be parallelized/cached
- Consider consolidating the 4 meta tasks (reflection, todo-brief, system-audit, innovation-scan) into a single daily meta-run to reduce scheduler overhead
- Add at least one employee delegation to test peer routing and skill picker telemetry

## 2026-12-08

### Went wrong
- 1 task failed in "events-competition-scan" template.

### Try next
- Optimize or retry the "events-competition-scan" task.
- Investigate why "events-competition-scan" is failing.

## 2026-12-07

### Went wrong
- No issues detected.

### Try next
- Optimize the 'quality.check' tool to reduce its average duration.
- Investigate why 'pipeline' jobs are consistently taking over 100 seconds.

## 2026-12-06

### Went wrong
- security.scan tool ran 2 times without any failures (avg duration 0s).
- africa-tech-alerts task failed 1 time out of 1 run (3798.1s average).

### Try next
- Review and possibly adjust the security.scan tool configuration to ensure it is not being used unnecessarily.
- Consider increasing the timeout for africa-tech-alerts task to ensure it completes within a reasonable time frame.
- Optimize or review the africa-tech-alerts task to improve its reliability.
- Investigate why africa-tech-alerts task is consistently failing.

## 2026-12-05

### Went wrong
- 3 insights:general-task tasks recorded 0 ok, 0 failed — they appear stuck or unaccounted for (not pending, not failed, not succeeded)
- weekly-rollup, weekly-improvement, deadline-reminders, and general-task all show 0s avg duration — likely no-op or skipped work

### Try next
- Investigate the 3 insights:general-task tasks — check job status, logs, and whether they're orphaned or awaiting input
- Audit weekly-rollup, weekly-improvement, deadline-reminders templates: verify they contain actual pipeline steps (not empty or conditional-no-op)
- Consider splitting the 150s pipeline jobs (world-ai-news, weekend-digest) into parallel sub-pipelines or caching research results to cut wall time
- Add a health-check alert for tasks stuck in "neither ok nor failed" state > 1 hour

## 2026-12-04

### Went wrong
- evening-recap task recorded 0 ok, 0 failed, avg 0s — appears to have not executed or produce output despite being scheduled

### Try next
- Add a lightweight health-check alert for any scheduled task that records 0 duration — catches silent skips early
- Consider consolidating pipeline steps where briefings share common fetch/summarize patterns to reduce per-task latency
- Investigate evening-recap: check scheduler logs and template config — it should produce a pipeline run comparable to other briefings (100–200s)

## 2026-12-03

### Went wrong
- No issues or failures were recorded.

### Try next
- No specific changes are needed as all tasks completed successfully and efficiently.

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
