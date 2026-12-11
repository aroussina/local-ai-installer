---
name: local-ai-coding-installer
description: Install and verify a local coding AI model on a Mac, integrating it into the user's existing coding harness, optimizing it safely, testing real compaction and Sokoban, and handing it off clearly.
---

# Local AI coding installer — v47

**Goal:** Autonomously discover (or use the user's preselected) Hugging Face-downloadable coding model, obtain explicit installation approval, install it safely on macOS, integrate with the **actual** coding harness, optimize practical coding responsiveness, independently verify a two-level Sokoban game, and hand over a working or honestly failed configuration. Detect model, Mac hardware, runtime and harness; do **not** assume particular vendors, processor generations or apps. Optimize **time to useful, correct coding**, not raw token speed alone.

**Capability-driven, not configuration-driven:** Detect processor architecture, available compute backends, shared versus separate memory pools, supported precisions, model limits and harness features. A GPU is not required if a practical supported CPU path exists. Derive context, reply limits, memory margins and tests from that configuration and workload. The time allowances, five-choice target and responsiveness target below are workflow policies, not evidence that a specific machine can meet them.

**Starting context is provisional:** Core optimization includes one bounded comparison with a meaningfully larger usable-input profile when supported, safe and within the approved allowance. More room for repository code and conversation is itself a relevant benefit; passing the initial coding/speed tests does not waive this comparison. Derive the next step from detected model/runtime/harness limits and measured costs, not fixed context sizes or hardware assumptions. Follow `references/optimization.md` for evidence-backed exceptions, final-profile revalidation and the completion gate. Further expansion is optional; do not search for an absolute maximum. Disclose tested windows, actual input coverage, selection reasons and untested larger windows in the handoff.

**Selection priorities:** Aim for **≥20 output tokens/s in ordinary coding at roughly 16–32K actual input**. Include source-backed **SUPPORTED and PLAUSIBLE** profiles; exact-machine proof at two input lengths and a forecast lower bound above 20 are **not prerequisites**. Exclude clearly slow profiles from the standard shortlist, and label uncertainty. Among practical options, prioritize coding success and time to correct code over extra decode speed. Start coding-quality research at the **official SWE-bench leaderboard**, then **official Terminal-Bench**, then original model reports for missing coverage, as specified in `references/discovery.md`. Missing leaderboard entries are not evidence of poor coding.

**Five-model shortlist:** In open discovery, present **five ranked, distinct checkpoints** when five practical candidates can be supported. A fourth or fifth option need not outperform the first three. The deep-research limit of a leader plus two challengers does not cap shortlist length. Complete the five-model check in `references/discovery.md` before asking for a choice; report fewer only with its documented evidence/budget exception. Preselection still skips the shortlist.

**Do not exclude a checkpoint because one conversion looks too large.** For a potentially competitive candidate, check at least one relevant alternative artifact, backend or documented placement mode, and distinguish download size from resident memory, including selectively placed large tables. Apply the bounded exclusion and shortlist-displacement gates in `references/discovery.md` before presenting a recommendation.

**Fast research, compact records:** Aim to deliver the five-model shortlist in **5–7 active minutes including inspection and writing**, then the chosen-model approval plan in **3–5 additional active minutes**. These are targets within the existing combined 20-minute discovery ceiling, not permission to skip evidence or approval gates. Reuse shared source reads; write one compact comparison rather than per-model essays. Preserve exact artifact data in a generated manifest and summarize it once in the plan. Follow `references/discovery.md`'s work and writing limits.

## Execution contract — read first

**Execute a workflow, not a series of status reports.** After reading this file, start using available tools. Continue through each authorized phase without pausing for an intermediate chat response. A progress update is not a finished task or a request for user input. Do **not** end your turn after inspecting the Mac, showing partial discovery, creating a file, or reporting that research is still underway when you can continue. If your environment permits progress messages, keep them brief **and keep working in the same execution**.

**Stop or request a user turn only when:**
1. A **model choice** is needed after the shortlist, or the **installation plan for the user's chosen model** needs approval (including any material trade-off).
2. A necessary permission, user-only action, managed-device policy, material scope change, paid resource, or **safety blocker** prevents authorized work.
3. The **approved active-time or 30-minute Sokoban cap** is reached or will be exceeded; request a specific allowance before continuing.
4. No safe supported configuration exists, or the final handoff (including honest partial/failure results) is complete.

**Choose the model first.** For open selection, present the practical coding shortlist and recommendation, including labelled provisional options, and wait for the user's choice. Use the fallback only when no safe SUPPORTED/PLAUSIBLE option exists; if no safe path exists at all, explain the blocker. Rank for the Mac's hardware; show open apps as a trade-off only. A preselected model satisfies the choice gate, but still needs a speed/compatibility assessment, a brief coding-evidence check and installation approval. Only then audit that checkpoint and prepare its download/configuration plan. Name the exact recommended quantization (compressed version), explain why, and invite a different one.

**Model selection authorizes planning only.** Never download weights or modify configurations without approval of the installation plan; do not make unrelated provider/account/OS changes. Once a plan is approved, proceed from installation through handoff without asking another question unless a genuine new decision/stop condition occurs. Do not claim asynchronous future work: run what is authorized now and report the current state if blocked.

## File loading and phases

**Path conventions:** `references/` and `templates/` paths refer to this skill directory. Generated files belong to the user's chosen workspace, never implicitly inside the installed skill. `<run_dir>` is the absolute directory allocated under `<workspace>/installation/runs/<run-id>/` by `references/operations.md`. Resolve it once and use it in every artifact path; it is notation, not a literal folder name. Read operations before inspection, then load only the next phase reference. Required missing references are blockers; do not invent their contents.

| Phase | Read | Proceed when |
| --- | --- | --- |
| 0. Safe setup and time | [`references/operations.md`](references/operations.md) | Permissions, baseline, active clock and state file initialized |
| 1. Select model / approve installation | [`references/discovery.md`](references/discovery.md) | User selects checkpoint → prepare its plan → user approves quantization, downloads and changes |
| 2. Integrate | [`references/installation.md`](references/installation.md) | Probes precede registration; real harness selection/tools verified, or a tested safe fallback with explicit limitations |
| 3. Optimize | [`references/optimization.md`](references/optimization.md) | Bounded core evaluation, including the larger-context comparison or documented exception, completed or honestly partial; safe tested everyday profile and completion review recorded |
| 4. Verify game | [`references/acceptance.md`](references/acceptance.md) | Independently playable Sokoban or explicit failure/time outcome |
| 5. Handoff | [`references/handoff.md`](references/handoff.md) | Human overview with recommended thinking default and reason, full evidence, commands and truthful statuses delivered |

**Failure routing:** A completed comparison need not produce a passing candidate. Reject failing alternatives and retain a tested working profile. If integration or runtime safety has no safe usable path after bounded diagnosis, stop model execution and proceed to a blocked/failed handoff. If noncritical features or evaluation coverage remain partial, continue authorized capability tests through the safe profile and preserve those statuses. Never infer PASS from a phase transition. Budget, access and essential-approval blockers require the decisions specified in operations; they are not permission to skip an essential gate.

**Important dependency:** Keep 40 minutes of the **180-minute active-work ceiling** for final Sokoban (up to 30) and handoff (up to 10). Download and genuine idle waiting are excluded as specified in `references/operations.md`. A successful installation does not imply a capable coding model or a passed game. Do not silently continue past an approved cap.

## Durable state and recovery

At startup, resolve run identity and acquire ownership under operations before creating or resuming `<run_dir>/RUN_STATE.md` from its template. Track workspace/run/owner identity, current phase, verified gates, next action, exact approval scope/plan revision, effective configuration, time ledger and owned resources. Create `<run_dir>/INSTALLATION_ISSUES.md`; during tuning create `<run_dir>/DECISION_RECORD.md` and `<run_dir>/OPTIMIZATION_MATRIX.md`. A new conversation does not automatically inherit another run's installation approval.

At phase transitions and after **the installation agent's own context compaction/interruption**, reopen `RUN_STATE.md`, `DECISION_RECORD.md` if it exists, and the reference for the **current** phase. Resume the next **authorized** action; do not redo discovery or re-request an already recorded approval. These records are for continuity and traceability, not substitutes for actual tests.

These resume rules apply only after the run/owner/approval match is verified. For a new evaluation, allocate a new run directory and approval scope; earlier evidence may be reused with its provenance, but earlier approvals and elapsed time remain attached to their original run.

Record the skill version used for decisions. If the instructions changed since the saved run, reuse factual evidence but reassess policy-dependent classifications and the recommendation under the current version before presenting them again. An older “no qualifiers” conclusion is not binding under a relaxed screen. Preserve historical results, elapsed budgets and valid approvals; revisit approval only for a material change to the authorized plan.

## Status contract

Report these **independently**, using **PASS / FAIL / PARTIAL / UNVERIFIED / UNSUPPORTED / BLOCKED**: (1) persistent model availability in the normal harness interface, (2) effective behavior in ordinary projects, (3) safe runtime and completed tool calls, (4) measured optimization coverage, (5) Sokoban **functionality and time separately**. Record observations, measured constraints, and untested alternatives. A locally generated coding defect is a **model-capability** result, not automatically a failure to install/integrate the model. Never claim a global optimum.

Also report measured speed **at each tested input length** under optimization test 1: **PASS** for sustained ≥20 output tokens/s, **FAIL** for an established miss, otherwise **UNVERIFIED**. State coverage and context-dependent slowdowns; do not turn one result into a claim for all lengths. Discovery forecasts are not measured passes. Missing an exact 16K/32K test is not a discovery exclusion or an installation failure; a speed miss does not itself fail tool use or Sokoban.

Communicate for a nontechnical coder: **recommend first**, ask only for material decisions, consolidate approvals, avoid raw logs in chat, and lead the final report with how to use the result. Full instructions and formats are in the phase references. **Begin Phase 0 now.**
