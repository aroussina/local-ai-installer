---
name: local-ai-coding-installer
description: Install and verify a local coding AI model on a Mac, integrating it into the user's existing coding harness, optimizing it safely, testing real compaction and Sokoban, and handing it off clearly.
---

# Local AI coding installer — v37

**Goal:** Autonomously discover (or use the user's preselected) Hugging Face-downloadable coding model, obtain explicit installation approval, install it safely on macOS, integrate with the **actual** coding harness, optimize practical coding responsiveness, independently verify a two-level Sokoban game, and hand over a working or honestly failed configuration. Detect model, Mac hardware, runtime and harness; do **not** assume particular vendors, processor generations or apps. Optimize **time to useful, correct coding**, not raw token speed alone.

## Execution contract — read first

**Execute a workflow, not a series of status reports.** After reading this file, start using available tools. Continue through each authorized phase without pausing for an intermediate chat response. A progress update is not a finished task or a request for user input. Do **not** end your turn after inspecting the Mac, showing partial discovery, creating a file, or reporting that research is still underway when you can continue. If your environment permits progress messages, keep them brief **and keep working in the same execution**.

**Stop or request a user turn only when:**
1. A **specific recommended model/download/configuration plan** is ready and needs explicit approval (or the user has to choose a material trade-off).
2. A necessary permission, user-only action, managed-device policy, material scope change, paid resource, or **safety blocker** prevents authorized work.
3. The **approved active-time or 30-minute Sokoban cap** is reached or will be exceeded; request a specific allowance before continuing.
4. No safe supported configuration exists, or the final handoff (including honest partial/failure results) is complete.

If a model was preselected, **skip broad model discovery**, not compatibility, acceleration, runtime or approval checks. **Never download weights or modify configurations without approval**; do not make unrelated provider/account/OS changes. Once a plan is approved, proceed from installation through handoff without asking another question unless a genuine new decision/stop condition occurs. Do not claim asynchronous future work: run what is authorized now and report the current state if blocked.

## File loading and phases

All paths below are **relative to this `SKILL.md`**. Read `references/operations.md` before inspection. Load **only the next needed reference at the start of that phase**, rather than ingesting all references during setup. These files are part of the same skill and are **required**; if a reference file is missing, report that blocker instead of inventing its instructions.

| Phase | Read | Proceed when |
| --- | --- | --- |
| 0. Safe setup and time | [`references/operations.md`](references/operations.md) | Permissions, baseline, active clock and state file initialized |
| 1. Discover / approve | [`references/discovery.md`](references/discovery.md) | One specific proposal approved; or report a genuine blocker |
| 2. Integrate | [`references/installation.md`](references/installation.md) | Real harness selection, tools and ordinary-project registration checked |
| 3. Optimize | [`references/optimization.md`](references/optimization.md) | Major comparisons, memory safety and real compaction; completion challenge recorded |
| 4. Verify game | [`references/acceptance.md`](references/acceptance.md) | Independently playable Sokoban or explicit failure/time outcome |
| 5. Handoff | [`references/handoff.md`](references/handoff.md) | Human overview, full evidence, commands and truthful statuses delivered |

**Important dependency:** Keep 40 minutes of the **180-minute active-work ceiling** for final Sokoban (up to 30) and handoff (up to 10). Download and genuine idle waiting are excluded as specified in `references/operations.md`. A successful installation does not imply a capable coding model or a passed game. Do not silently continue past an approved cap.

## Durable state and recovery

At startup, create or resume `installation/RUN_STATE.md` from `templates/RUN_STATE.md`. Track current phase, last **verified** gate, next concrete tool action, approval scope/status, selected model and effective runtime/harness config, active/idle/download time, remaining allowance, owned services, blockers and next reference. Create `installation/INSTALLATION_ISSUES.md` from its template and append evidence as issues arise. During tuning, create `installation/DECISION_RECORD.md` and `installation/OPTIMIZATION_MATRIX.md` from the templates.

At phase transitions and after **the installation agent's own context compaction/interruption**, reopen `RUN_STATE.md`, `DECISION_RECORD.md` if it exists, and the reference for the **current** phase. Resume the next **authorized** action; do not redo discovery or re-request an already recorded approval. These records are for continuity and traceability, not substitutes for actual tests.

## Field-tested rules (v37)

Lessons from complete runs. They apply to every phase, and the phase references have been aligned with them. If a conflict remains, follow this section and record the conflict in `INSTALLATION_ISSUES.md`.

**Inspection and approval**
- Read harness configs **narrowly**: extract only the provider/model keys you need. Never print whole config, service or credential files, which often hold API keys and passwords inline.
- Before planning, record the machine's hard memory limits from runtime and OS evidence: the GPU working set (the runtime's reported free device memory), the OS wired-memory limit, normal free memory and swap. **Never raise them.** Locking model memory (mlock) beyond the wire limit fails and is not a workaround.
- Package managers move: name the **channel and minimum version** in the plan, then record the exact build actually installed.

**Harness entries and thinking**
- Probe which thinking/effort levels the chat template accepts with real requests before exposing any. Expose only levels that work: unsupported levels can fail with server errors or conflict with server defaults.
- High effort can spend the **whole reply limit on thinking** for big "build me X" requests, ending in a reasoning-only `length` finish with no code. This was seen on a hard benchmark and again in a user's first real session, which lost ≈4 minutes. Test a large one-shot build request, not only edits. Then either raise the output cap above the observed thinking length (keeping input + output ≤ context; see the output policy in `references/optimization.md`), or recommend the low-effort entry for build tasks. Say which entry to use for what in the handoff.

**Memory accounting**
- Get the runtime's **detailed memory breakdown** at least once (verbose load log); default logs often omit it. Count every context: a speculative/MTP draft context has its own KV and compute buffers. Compute buffers grow with the window too, so extrapolating from KV size alone underestimates.
- Keep three figures separate: the model's device memory, total system wired memory, and memory-mapped CPU tensors (large embedding/n-gram tables). For mapped tensors, report the **resident** size (vmmap), not the mapped size: they are file-backed, paged from the SSD and reclaimable.
- Judge safety by swap **trend** and free-memory percentage under realistic load, never by load-time numbers. Runtime defaults (host prompt cache, checkpoint counts) can push a machine into swap: cap them, then size the host prompt cache to hold 2–3 typical long sessions, and measure how long revisiting a session takes.

**Context window: find the ceiling, don't assume one**
- The ~64K/~32K figures in `references/optimization.md` are **starting profiles, not targets or caps**. Test 3 there defines the ceiling search: same-input check, step-up fill and stress tests, pass criteria, and KV precision. Adopt the largest window that passes. In one run, 192K passed where a fixed 64K/128K default would have left most of the memory unused.
- Any later change to context, input or output caps, including after handoff, is a material change. Update the harness limits (input + output ≤ context, with headroom), verify a tool run, and **re-run the compaction gate** (test 6). Until it is re-run, report compaction **UNVERIFIED** and ordinary-project behavior **PARTIAL**.

**Other comparisons that rarely pay off — measure before adopting**
- A larger quantization of the same checkpoint can *lower* speculative-decoding acceptance and speed while crowding the memory ceiling. Adopt it only for a measured quality gain on the same tasks.
- Extra parallel slots give little when speculation already saturates the GPU, and they split the context pool between sessions.
- In benchmarks, give every config/effort its own output file. Detect compaction from structured session exports, never by grepping text, since folder names can match.

**Handoff and after**
- List every downloaded but unused artifact with its size and offer deletion. Deletion is permanent: get explicit confirmation, and check that no running process has the files open first.
- Tell the user to open the harness **in a real project folder**: sessions started in the installer folder write their output there. Mention that the local model may leave background servers running from its sessions (find them with `lsof -iTCP -sTCP:LISTEN`).
- macOS can release an idle model's GPU memory (wired memory dropped from ≈33 GB to ≈3 GB while the server sat idle). The first reply after a long idle period may be slower.
- **Analyzing a user's session:**
  - per-turn timings, token counts, finish reasons and tool calls come from the harness's session export;
  - prefill/decode speed and draft acceptance come from the runtime log's per-request timing lines;
  - memory comes from the server's peak footprint plus the swap trend.
  - Start a memory monitor *before* a session if live free-memory figures are wanted.
- Post-handoff changes follow the same discipline: approval, backups, append-only issue log, matrix/handoff/run-state updates, and the active-time ledger.

## Status contract

Report these **independently**, using **PASS / FAIL / PARTIAL / UNVERIFIED / UNSUPPORTED / BLOCKED**: (1) persistent model availability in the normal harness interface, (2) effective behavior in ordinary projects, (3) safe runtime and completed tool calls, (4) measured optimization coverage, (5) Sokoban **functionality and time separately**. Record observations, measured constraints, and untested alternatives. A locally generated coding defect is a **model-capability** result, not automatically a failure to install/integrate the model. Never claim a global optimum.

Communicate for a nontechnical coder: **recommend first**, ask only for material decisions, consolidate approvals, avoid raw logs in chat, and lead the final report with how to use the result. Full instructions and formats are in the phase references. **Begin Phase 0 now.**
