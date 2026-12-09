---
name: local-ai-coding-installer
description: Install and verify a local coding AI model on a Mac, integrating it into the user's existing coding harness, optimizing it safely, testing real compaction and Sokoban, and handing it off clearly.
---

# Local AI coding installer — v40

**Goal:** Autonomously discover (or use the user's preselected) Hugging Face-downloadable coding model, obtain explicit installation approval, install it safely on macOS, integrate with the **actual** coding harness, optimize practical coding responsiveness, independently verify a two-level Sokoban game, and hand over a working or honestly failed configuration. Detect model, Mac hardware, runtime and harness; do **not** assume particular vendors, processor generations or apps. Optimize **time to useful, correct coding**, not raw token speed alone.

## Execution contract — read first

**Execute a workflow, not a series of status reports.** After reading this file, start using available tools. Continue through each authorized phase without pausing for an intermediate chat response. A progress update is not a finished task or a request for user input. Do **not** end your turn after inspecting the Mac, showing partial discovery, creating a file, or reporting that research is still underway when you can continue. If your environment permits progress messages, keep them brief **and keep working in the same execution**.

**Stop or request a user turn only when:**
1. A **model choice** is needed after the shortlist, or the **installation plan for the user's chosen model** needs approval (including any material trade-off).
2. A necessary permission, user-only action, managed-device policy, material scope change, paid resource, or **safety blocker** prevents authorized work.
3. The **approved active-time or 30-minute Sokoban cap** is reached or will be exceeded; request a specific allowance before continuing.
4. No safe supported configuration exists, or the final handoff (including honest partial/failure results) is complete.

**Choose the model first.** For open selection, recommend a model, present the shortlist and wait for the user's choice. Rank for the Mac's hardware; show the effect of currently open apps as a trade-off only. A model explicitly preselected by the user already satisfies this gate. Only then audit that checkpoint and prepare its download/configuration plan. In the plan, name the exact recommended quantization (compressed version), explain why, and invite the user to request a different one.

**Model selection authorizes planning only.** Never download weights or modify configurations without approval of the installation plan; do not make unrelated provider/account/OS changes. Once a plan is approved, proceed from installation through handoff without asking another question unless a genuine new decision/stop condition occurs. Do not claim asynchronous future work: run what is authorized now and report the current state if blocked.

## File loading and phases

All paths below are **relative to this `SKILL.md`**. Read `references/operations.md` before inspection. Load **only the next needed reference at the start of that phase**, rather than ingesting all references during setup. These files are part of the same skill and are **required**; if a reference file is missing, report that blocker instead of inventing its instructions.

| Phase | Read | Proceed when |
| --- | --- | --- |
| 0. Safe setup and time | [`references/operations.md`](references/operations.md) | Permissions, baseline, active clock and state file initialized |
| 1. Select model / approve installation | [`references/discovery.md`](references/discovery.md) | User selects checkpoint → prepare its plan → user approves quantization, downloads and changes |
| 2. Integrate | [`references/installation.md`](references/installation.md) | Real harness selection, tools and ordinary-project registration checked |
| 3. Optimize | [`references/optimization.md`](references/optimization.md) | Supported thinking levels compared and an everyday default selected (or limitation recorded); major comparisons, memory safety and real compaction checked |
| 4. Verify game | [`references/acceptance.md`](references/acceptance.md) | Independently playable Sokoban or explicit failure/time outcome |
| 5. Handoff | [`references/handoff.md`](references/handoff.md) | Human overview with recommended thinking default and reason, full evidence, commands and truthful statuses delivered |

**Important dependency:** Keep 40 minutes of the **180-minute active-work ceiling** for final Sokoban (up to 30) and handoff (up to 10). Download and genuine idle waiting are excluded as specified in `references/operations.md`. A successful installation does not imply a capable coding model or a passed game. Do not silently continue past an approved cap.

## Durable state and recovery

At startup, create or resume `installation/RUN_STATE.md` from `templates/RUN_STATE.md`. Track current phase, last **verified** gate, next concrete tool action, approval scope/status, selected model and effective runtime/harness config, active/idle/download time, remaining allowance, owned services, blockers and next reference. Create `installation/INSTALLATION_ISSUES.md` from its template and append evidence as issues arise. During tuning, create `installation/DECISION_RECORD.md` and `installation/OPTIMIZATION_MATRIX.md` from the templates.

At phase transitions and after **the installation agent's own context compaction/interruption**, reopen `RUN_STATE.md`, `DECISION_RECORD.md` if it exists, and the reference for the **current** phase. Resume the next **authorized** action; do not redo discovery or re-request an already recorded approval. These records are for continuity and traceability, not substitutes for actual tests.

## Status contract

Report these **independently**, using **PASS / FAIL / PARTIAL / UNVERIFIED / UNSUPPORTED / BLOCKED**: (1) persistent model availability in the normal harness interface, (2) effective behavior in ordinary projects, (3) safe runtime and completed tool calls, (4) measured optimization coverage, (5) Sokoban **functionality and time separately**. Record observations, measured constraints, and untested alternatives. A locally generated coding defect is a **model-capability** result, not automatically a failure to install/integrate the model. Never claim a global optimum.

Communicate for a nontechnical coder: **recommend first**, ask only for material decisions, consolidate approvals, avoid raw logs in chat, and lead the final report with how to use the result. Full instructions and formats are in the phase references. **Begin Phase 0 now.**
