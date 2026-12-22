# Lessons learned from daily reflections

Auto-generated from `_naxion/reflections/*.md`. Each daily reflection's *What went wrong* and *What to try next* bullets land here. The governance loader prepends this file to every agent system prompt, so yesterday's findings become today's hard rules.

**Rule for the agent reading this:** treat every bullet under *Went wrong* as a known failure mode to avoid this turn. Treat every bullet under *Try next* as a preferred next-step pattern for similar tasks.

---

## 2026-12-21

### Try next
- Enable peer delegation for any future high‑duration tasks to distribute load and provide redundancy.
- Split the `innovation-scan` (760 s) into smaller sub‑tasks or run it during off‑peak hours to reduce single‑job latency.
- Assign at least one employee to monitor the `pipeline` runs, especially the >200 s jobs.
