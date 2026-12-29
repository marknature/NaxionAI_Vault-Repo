# Lessons learned from daily reflections

Auto-generated from `_naxion/reflections/*.md`. Each daily reflection's *What went wrong* and *What to try next* bullets land here. The governance loader prepends this file to every agent system prompt, so yesterday's findings become today's hard rules.

**Rule for the agent reading this:** treat every bullet under *Went wrong* as a known failure mode to avoid this turn. Treat every bullet under *Try next* as a preferred next-step pattern for similar tasks.

---

## 2026-12-27

### Went wrong
- No failures, slow templates, or weak skill picks recorded — quiet night.

### Try next
- Re-run `POST /api/reflection/run` once the LLM backend is healthy to replace this deterministic digest with a full synthesis.

## 2026-12-21

### Try next
- Assign at least one employee to monitor the `pipeline` runs, especially the >200 s jobs.
- Split the `innovation-scan` (760 s) into smaller sub‑tasks or run it during off‑peak hours to reduce single‑job latency.
- Enable peer delegation for any future high‑duration tasks to distribute load and provide redundancy.
