# Local AI installer — run state

> Create this file as `installation/RUN_STATE.md` at run start. Update at each phase transition, material choice, approval, budget checkpoint, and agent compaction/recovery. **Placeholders are not evidence of completed actions.**

- Run started (local timestamp): NOT_STARTED
- Phase: 0 — safe inspection
- Phase reference to load: references/operations.md
- Last VERIFIED gate / evidence: NONE
- **Next concrete tool action:** Read operations rules; inspect machine and installed harness
- Blocker / next user decision: NONE
- Model selection (checkpoint, user's wording/time or preselection): NOT_SELECTED
- Selected checkpoint and artifact: UNSELECTED
- Runtime / build and actual harness / version: UNVERIFIED
- Approved scope (exact model, weights, runtime, accelerators, paths, actions): NONE
- Installation approval (quantization, scope, user's wording/time): NOT_REQUESTED
- Config now in effect (model, C/I/O/T, cache, acceleration): UNVERIFIED
- Owned services and current state: NONE

## Active-time ledger

- Overall active allowance: 180 min (unless user explicitly approves more)
- Overall active time consumed: 0 min (verify before changing)
- Remaining active allowance: 180 min
- Discovery active time: 0 / 20 min maximum
- Sokoban active time: NOT_STARTED / 30 min maximum
- Reserve for Sokoban + handoff: 40 min
- Download-only intervals excluded: NONE
- Genuine idle/approval-wait intervals excluded: NONE
- Concurrent activity accounting: not yet applicable
- Extra time explicitly approved: NONE

## Gate statuses

| Gate | Status | Evidence / next required action |
| --- | --- | --- |
| User chose a model (or explicitly preselected it) | UNVERIFIED | WAITING_FOR_MODEL_SELECTION when shortlist presented |
| Installation plan for that checkpoint and quantization | UNVERIFIED | WAITING_FOR_INSTALL_APPROVAL when plan presented |
| Scoped installation approval received | BLOCKED | |
| Safe weights and runtime installed | UNVERIFIED | |
| Persistent harness model selection | UNVERIFIED | |
| Ordinary-project inheritance | UNVERIFIED | |
| Optimization completion challenge | UNVERIFIED | |
| Genuine automatic compaction and continuation | UNVERIFIED | |
| Sokoban functionality | UNVERIFIED | |
| Sokoban within active-time cap | UNVERIFIED | |
| Final handoff | UNVERIFIED | |

## After compaction/interruption

1. Read this state and the *current* phase reference from the skill folder.
2. Read `installation/DECISION_RECORD.md` if it exists.
3. Verify current tool/service/approval state if stale. Resume the **next authorized action**, not an already completed phase. Do not claim background work continued unless independently verified.
