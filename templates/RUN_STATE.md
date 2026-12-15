# Local AI installer — run state

> Create as `<run_dir>/RUN_STATE.md` after resolving run identity/ownership. Update at phase transitions, material decisions, approval, budget checkpoints and recovery. Placeholders are not evidence.

- Run started (local timestamp): NOT_STARTED
- Skill version used for current policy decisions: RECORD_FROM_SKILL
- Run ID / absolute workspace / absolute run directory: TO_RESOLVE
- Owner identity / nonce / acquired / last independently verified: NOT_OWNED
- Workspace lock / account-resource locks / conflicts: NONE
- Run mode: NEW / EXPLICIT_RESUME (record evidence; do not infer another run's approval)
- Prior evidence reused and provenance / approved scope imported: NONE (new runs do not import approval)
- Phase: 0 — safe inspection
- Phase reference to load: references/operations.md
- Last VERIFIED gate / evidence: NONE
- **Next concrete tool action:** TO_PLAN
- Blocker / next user decision: NONE
- Model selection (checkpoint, user's wording/time or preselection): NOT_SELECTED
- Quantization selection (exact build, user's wording/time or preselection): NOT_SELECTED
- Selected checkpoint and artifact: UNSELECTED
- Discovery speed evidence class / source input lengths / forecast: NOT_ASSESSED (SUPPORTED / PLAUSIBLE / BELOW TARGET / UNKNOWN; no exact two-point proof required)
- Coding-quality source comparison / verdict: NOT_ASSESSED (official SWE-bench first; Terminal-Bench and original-report fallbacks; record comparable or unresolved)
- Open-selection shortlist completion: target=5 distinct checkpoints; presented=NOT_STARTED; completion pass/evidence or specific shortage/budget exception=NONE (preselection: NOT_APPLICABLE)
- Exception request / disclosed speed-quality uncertainty / installation approval: NONE
- Final-profile measured speed by actual input length / coverage: UNVERIFIED (≥20 target result per tested length, not inferred from discovery)
- Runtime / build: UNVERIFIED
- Detected harness targets / editions / interfaces / versions and shared configuration: NOT_INSPECTED
- Selected harness targets / exact user wording and time / pending decision: NOT_SELECTED
- Per-target integration results / selector / evidence: UNVERIFIED
- Thinking controls per target (documented level or range → harness selector → observed runtime value; missing/ignored/unverified choices and reasons): UNVERIFIED
- Approved scope (exact model, weights, runtime, accelerators, paths, actions): NONE
- Installation approval (quantization, scope, user's wording/time): NOT_REQUESTED
- Approved plan revision / immutable manifest snapshot / SHA-256: NONE
- Runtime policy: NOT_APPROVED (pinned or explicitly bounded channel/source/version/change scope)
- Config now in effect (model, C/I/O/T, cache, acceleration): UNVERIFIED
- Owned services and current state: NONE

## Active-time ledger

- Overall active allowance: 180 min (unless user explicitly approves more)
- Overall active time consumed: 0 min (verify before changing)
- Remaining active allowance: 180 min
- Discovery active time: 0 / 20 min maximum
- Allocated shortlist boundary / reserved audit allowance: TO_PLAN (preserve at least five minutes initially)
- Time to shortlist, including inspection/writing: NOT_STARTED (target 5–7 active min)
- Chosen-artifact audit/plan active time: NOT_STARTED (target 3–5 additional min; same combined 20-min ceiling)
- Research target overrun cause, if any: NONE (retrieval / necessary audit / documentation; brief evidence)
- Sokoban active time: NOT_STARTED / 30 min maximum
- Reserve for Sokoban + handoff: 40 min
- Core evaluation plan / estimated remaining cost / protected boundary: NOT_STARTED
- Optional exploration allowance / selected experiments / explicit additional comparisons: NONE
- Memory policy: TO_DECLARE (topology, metrics/units, byte margins, interval/window, sustained thresholds and reasons)
- Effective context arithmetic: TO_VERIFY (C, O, I if present, extra reserve, U, real compaction threshold; no double counting)
- Search for the largest fast context / reserved trial, refinement and revalidation cost: NOT_PLANNED (C/O/I/R_extra/U, operating budgets, fixed/managed settings, speed and safety criteria, resolution, next trial)
- Context coverage / selection: UNVERIFIED (configured windows versus actual tested input, largest pass, nearest rejection or verified limit and reason, unresolved range and next trial)
- Download-only intervals excluded: NONE
- Genuine idle/approval-wait intervals excluded: NONE
- Concurrent activity accounting: not yet applicable
- Extra time explicitly approved: NONE

## Gate statuses

| Gate | Status | Evidence / next required action |
| --- | --- | --- |
| User chose a model (or explicitly preselected it) | UNVERIFIED | WAITING_FOR_MODEL_SELECTION when shortlist presented |
| User chose a quantization for that checkpoint | UNVERIFIED | WAITING_FOR_QUANT_SELECTION when asking which build to plan for |
| Coding harness targets selected | UNVERIFIED | WAITING_FOR_HARNESS_SELECTION after quant selection if the target set is unresolved |
| Installation plan for that checkpoint and quantization | UNVERIFIED | WAITING_FOR_INSTALL_APPROVAL when plan presented |
| Scoped installation approval received | UNVERIFIED | Mark BLOCKED if required approval prevents progress. |
| Safe weights and runtime installed | UNVERIFIED | |
| Persistent harness model selection | UNVERIFIED | |
| Ordinary-project inheritance | UNVERIFIED | |
| Core optimization coverage | UNVERIFIED | Coverage is separate from task/candidate success |
| Largest fast context or evidence-backed limit | UNVERIFIED | Record largest pass, rejection or verified limit, and resolution. A budget-, access- or evidence-limited search remains PARTIAL. |
| Optional exploration / completion review | UNVERIFIED | No claim of absolute optimum or maximum context |
| Genuine automatic compaction and continuation | UNVERIFIED | |
| Sokoban functionality | UNVERIFIED | |
| Sokoban within active-time cap | UNVERIFIED | |
| Phase 4 served artifact / URL / reset / ownership / launch timestamp | UNVERIFIED | Same game clock includes any relaunch during handoff |
| Final handoff | UNVERIFIED | |

## Recovery

Follow Operations in the installed skill for the recovery sequence and ownership checks.
