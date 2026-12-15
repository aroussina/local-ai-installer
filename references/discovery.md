# Phase 1: inspect the machine and resolve the next decision

Start here after run setup in [Operations](operations.md). This phase is read-only apart from the run records. Do not load models, download weights or edit runtime/harness settings. Inspection, selection and approval preparation use **one [discovery clock](operations.md#active-time-and-budget)**. Moving between guides or resuming a run does not restart it.

## Inspect once

- Record OS, processor, supported CPU/accelerator backends, memory pools, storage, live pressure/swap, desktop load and runtime versions/ownership. Record exposed allocation limits or mark them unknown. A CPU-only setup is eligible on its actual fit and responsiveness.
- Estimate a useful coding workload with room for a reply. Count unified memory once; budget separate host/device pools individually. Include OS/app headroom, resident weights, cache, work buffers, optional companions and any resident portion of mapped tables. The mapping is neither always fully resident nor always free. Budget the entire download and temporary duplicates separately on disk. Treat open apps as a user trade-off and recheck live conditions before loading.
  Until a checkpoint is chosen, label sizing assumptions as screening estimates. Derive the selected model’s profile afresh; do not promote a shortlist estimate to a configured limit.

### Inventory installed coding tools

Run this bounded, read-only scan before presenting harness choices. A negative result from one check does not rule out the other installation forms.

1. **Terminal tools:** Check the session's `PATH` and common user-local and package-manager bin directories. Include user-named tools in the search. Verify candidate binaries by path and version. Report a miss as “not found on this session's PATH” if that is all you established.
2. **Standalone apps:** Check system and user Applications folders. Use app bundle metadata to confirm the display name, version and release channel. Treat an app-bundled CLI as part of its host unless a separate terminal entry point is verified.
3. **Editor integrations:** Check each installed editor or IDE separately, including any editions or release channels installed side by side. Use the names reported by each installation and its own plugin or extension inventory where available. Check both user-installed and bundled integrations; an empty user list does not rule out a built-in agent. Identify integrations by ID, publisher and display name where available, rather than by a product-name keyword alone. Record the edition, channel and profile checked when applicable, and flag anything inactive or unverified.
4. **Reconcile:** Record each target's name, interface, host/edition, version, evidence path, and known shared settings or compatibility limits. Deduplicate aliases to the same entry point, while retaining separately selectable interfaces. Track “installed” separately from “works with the selected local model”; audit the local connection only for the selected targets. Name any scan surface you couldn't verify. Inventory is not consent to integrate a target.

**Examples:** A plugin manifest can identify a coding agent even when no command for it is on `PATH`. A binary shipped inside that plugin does not establish a separate terminal installation. If two editor variants both bundle the same agent, report each as a target even if neither lists the agent among user-installed plugins.

## Follow the first unresolved decision only

Use the user’s exact choices, including ones volunteered together. Record them with their wording and time in `<run_dir>/RUN_STATE.md`. A named family may need clarification; a recommendation, foreground app or silence is not a selection. Treat an ambiguous, unavailable or incompatible choice as unresolved and explain the conflict. On verified recovery preserve valid scoped approval and resume the first unmet gate. No previous installation logs are needed for a new run.

| What is missing? | What to do now |
| --- | --- |
| **Model** | Load [model-selection.md](model-selection.md). Present the ranked shortlist, record `WAITING_FOR_MODEL_SELECTION`, ask for the checkpoint and stop. Skip this guide entirely for a preselected checkpoint. |
| **Quantization** | With the model known, load [quant-selection.md](quant-selection.md). Recommend a build with evidence, record `WAITING_FOR_QUANT_SELECTION`, ask which build to plan for and stop. |
| **Coding harnesses** | With the quant known, use the harness question below. Record `WAITING_FOR_HARNESS_SELECTION`, ask only which targets to integrate and stop. |
| **Approval** | With all three choices known, load [installation-approval.md](installation-approval.md). The installer chooses the inference engine before selecting accelerators, pinning builds or preparing the manifest. This is a technical decision, not a fourth selection question. Record `WAITING_FOR_INSTALL_APPROVAL` when the audited plan is ready. |

Load a guide when its row applies, not all three at phase entry. After a reply, record the choice and return to the table. Do not bundle the next decision into the current question.

## Harness question

List the detected targets with short identifiers and ask which **one, several, or all** to integrate. With one target, ask whether to use it; with none, explain the blocker or offer a concrete fallback. “All” means the presented list. Resolve ambiguous names and flag unverified support. If an exact set was supplied earlier, retain it unless there is a material conflict. Explain shared settings and prefer an isolated profile where needed; the final plan must disclose and obtain approval for unavoidable effects on other targets.
