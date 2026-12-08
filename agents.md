# Agents routing table

This file tells Naxie which vault folders, databases, or skills to check
FIRST for a given kind of task — before falling back to a broader search or
the public web. Edit the table below to match how YOUR organization actually
stores things. Naxie reads this file at planning time (cached ~60s, so an
edit takes effect within a minute).

| Task type | Check first | Notes |
|---|---|---|
| Finance / revenue / invoices / expenses | a connected finance database (`db.list_sources`), `2-Permanent/` | Never guess a number — pull it from the source. |
| Sales / CRM / pipeline / deals | a CRM connector | |
| Marketing / campaigns / objections / call themes | `_wiki/` (compiled) | Raw call transcripts live in `_archive/`; only the nightly compile writes `_wiki/`. |
| Operations / SOPs / how-we-do-X / policies | `2-Permanent/`, `_wiki/` | |
| "What did we learn from recent calls/videos/notes?" | `_wiki/` first, `_archive/` for the source material | |

## Folder ownership

- **`_archive/`** — RAW captures: call transcripts, YouTube transcripts,
  voice notes, pasted documents. You and Naxie's capture primitives
  (`vault.capture_note`, `vault.capture_youtube`) write here.
- **`_wiki/`** — COMPILED, distilled knowledge. Written ONLY by the
  nightly wiki-compile job — a direct write here is refused. Add raw
  material to `_archive/` and let the next compile turn it into a wiki
  entry instead.
- **`0-Inbox/` / `2-Permanent/`** — your personal Zettelkasten (fleeting →
  permanent notes). Unrelated to the Archive/Wiki split above.

## Identity rule

Always search the vault (`vault.search`) before answering from general
knowledge. If the vault or a connected database/connector already has the
answer, use it - never answer a business question from training data when
the operator's own systems cover it.

## Proposal rule (operator-supplied, never invented)

Before producing a plan, recommendation, or draft, get these from the operator. If any is missing, ask for it in one tight question - do not fill gaps with plausible-sounding assumptions.

1. **Purpose (why)** - what problem this serves / why now.
2. **Meaning (objective)** - the point to push across; what "good" looks like.
3. **Judgement** - any decision that depends on information you don't have. Surface options; the call is theirs.

Reason: ungrounded proposals read convincing but are often half noise. The operator's cognitive load is not a reason to guess.
