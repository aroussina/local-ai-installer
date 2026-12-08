# v36 → v37: lessons from a complete run

1. **New "Field-tested rules" section in `SKILL.md`**, covering:
   - narrow config reads (no credential dumps);
   - recording the hard OS/GPU memory limits;
   - channel + minimum version in plans;
   - probing thinking levels and the high-effort output-starvation risk on build requests;
   - memory accounting (verbose breakdown, draft contexts, resident vs mapped tensors, swap trend, host-cache sizing);
   - comparisons that rarely pay off;
   - handoff additions: unused artifacts, project folder, servers the model leaves running, idle GPU release, session-analysis recipe, and the same record-keeping after handoff.
2. **Context sizing changed from "64K preferred, 128K stretch" to a ceiling search.** `references/optimization.md` now treats ~64K/~32K as starting profiles. Test 3 defines a same-input check, step-up fill and stress tests, pass criteria and KV-precision rules, and the largest passing window is adopted. Output-cap guidance now says to raise O when reasoning-only `length` finishes occur.
3. **Contradictions resolved:**
   - The fixed 64K/128K defaults conflicted with the new rule to step up to the largest safe window.
   - The new rule allowed skipping a compaction re-run after a limit change, which test 6 forbids. A re-run is now required, or compaction is UNVERIFIED and ordinary-project behavior PARTIAL.
   - "Apple Silicon" wording conflicted with the no-processor-assumption goal.
   - Discovery screened memory only at 16–32K input; it now also considers the largest plausible window.

# v35 → v36: structural refactor

**Purpose:** Fix the observed problem where an agent read a long monolithic instruction file, performed a few inspection/search calls, and stopped with a progress update but no model recommendation or approval request. The direct cause of that run is not proven; this revision addresses the missing execution/phase-stop contract without attributing it to a particular model or context exhaustion.

## Behavior changes

1. **Explicit execution contract:** Status messages are not allowed stopping conditions. First expected user turn is a **specific scoped approval plan**, unless blocked, not “research in progress.”
2. **Progressive reference loading:** `SKILL.md` directs the agent to read the next phase rather than all ~8,300 words at once. The full v35 technical tests remain in the six references.
3. **Durable phase state:** `installation/RUN_STATE.md` tracks the next concrete action, approvals, clock and recovery after compaction. Existing decision and optimization logs continue unchanged in purpose.
4. **Specific phase exits:** Discovery, integration, optimization, Sokoban and handoff have required outcomes. Partial observations are recorded but do not substitute for finishing the phase.
5. **Relative links and templates:** All files are supplied; stage references use stable file paths rather than old `§` references. Templates make record creation consistent, without pre-filling results.

## Source-section mapping

| Original v35 section | v36 destination |
| --- | --- |
| Objective / independent outcomes | `SKILL.md` |
| §0 user experience, approvals and time | `references/operations.md` |
| §1 model discovery and chosen-artifact acceleration audit | `references/discovery.md` |
| §2 safe install and harness integration | `references/installation.md` |
| §3 tuning, drafting, real compaction and completion gate | `references/optimization.md` |
| §4 exact two-level Sokoban and acceptance time | `references/acceptance.md` |
| §5 evidence, user report and launch | `references/handoff.md` |

## Non-goals

- No hardcoded model, drafter, Mac chip generation, coding harness or specific inference runtime.
- No new third-party dependencies or downloads required to **read** this skill.
- No relaxation of explicit approvals, safety guards, 180-minute active-work budget, 30-minute Sokoban cap, independent verification, or separate PASS/FAIL outcomes.
- No claim that this refactor is empirically better until tested with the intended agent.
