# v39 → v40: choose the model before planning its installation

- Shortlist first; audit downloads and runtime details only for the checkpoint the user selects. A preselection skips the shortlist.
- Rank against hardware capacity. Show open apps as a conditional trade-off and recheck actual memory pressure before loading.
- Name and explain the recommended quantization in the installation request. Users can approve it or change precision without repeating model discovery.

# v38 → v39: memory fit, shortlist estimates and tested thinking defaults

- Compare supported thinking levels on matched coding tasks; distinguish first-pass quality, repair time and output-limit failures.
- Verify the selected model-specific default in ordinary use and recommend it with measured evidence in both the written and chat handoffs.

- Compare resident weights and touched lookup-table pages across quality tiers; verify lazy SSD reads in the chosen backend and check residency during real coding.
- Give each shortlisted model an estimated output tokens/s range for the user's Mac, with its basis and uncertainty.
- Use labelled bullets for the main settings in the chat handoff; keep the written report's snapshot table.

# v37 → v38: image input and reply-limit scaling

Found after handoff, when the user built a larger browser game with the installed model.
- The session ended with a server error because the model read a screenshot and the harness sent the image to a text-only server.
- The model also hit the 16K reply limit twice at the default high thinking level. The context had grown to 128K, but the reply limit had stayed at its starting size.

1. **Image input is now researched, offered and declared.**
   - `references/discovery.md`: the ledger and finalist table record input types. A new image-input audit checks the model card and the conversion's file list for a vision companion file (for example `mmproj-*.gguf`). The approval request asks the user, with a recommendation, whether they want image support.
   - `references/installation.md`: new step 6. The harness entry must declare exactly the input types the server accepts. A real image read through the harness is a gate: the model describes the image, or the harness refuses it with a message and the session continues.
   - `references/optimization.md`: the memory breakdown counts the vision companion; the Generation category lists declared input types.
   - `references/handoff.md` and templates: an Images row in the snapshot, the approval plan and the chat handoff.
2. **The reply limit now scales with the context window.** `references/optimization.md` says to rescale O to about C/4 after the ceiling search (32K at 128K). O is capped by the model's maximum output and any harness clamp, and is never below 1.5× the longest output seen at the default effort. It goes below C/4, never under C/8, only when the harness reserves O out of usable input and the default-effort build fits well inside.
3. **The large build test now runs at the harness's default thinking effort** on the final C and O, using a fixture sized like a real small application. If the default cannot finish, raise O or make a lower-effort entry the default where the harness supports it; handoff advice alone is not enough.

# v36 → v37: lessons from a complete run, placed where they apply

1. **Lessons added to the phase references** (no separate lessons section):
   - `references/operations.md`: narrow config reads (no credential dumps); mlock is no way around OS memory limits; changes after handoff follow the same discipline and time ledger.
   - `references/discovery.md`: record the OS wired limit and GPU working set at inspection; name runtimes by channel and minimum version.
   - `references/installation.md`: record the exact installed build; probe the supported thinking/effort levels before exposing harness entries.
   - `references/optimization.md`:
     - benchmark hygiene (separate output files, compaction detection from session exports);
     - larger-quantization caution;
     - parallel-slot caution;
     - verbose memory breakdown including draft contexts and compute buffers;
     - resident vs mapped tensors;
     - large one-shot build test for high-effort output starvation;
     - compaction re-run after any C/I/O change;
     - swap-trend judgement and host-cache sizing.
   - `references/handoff.md`: which thinking entry to use for what; usage notes (project folder, servers the model leaves running, idle GPU release); offer to delete unused artifacts with confirmation.
   - `references/acceptance.md`: sources for analyzing later user sessions.
2. **Context sizing changed from "64K preferred, 128K stretch" to a ceiling search.** `references/optimization.md` now treats ~64K/~32K as starting profiles. Test 3 defines a same-input check, step-up fill and stress tests, pass criteria and KV-precision rules, and the largest passing window is adopted. Output-cap guidance now says to raise O when reasoning-only `length` finishes occur.
3. **Contradictions resolved:**
   - Removed the fixed 64K/128K defaults.
   - A compaction re-run is required after limit changes (otherwise UNVERIFIED/PARTIAL).
   - Discovery memory screening now also considers the largest plausible window.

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
