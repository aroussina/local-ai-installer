# Proposed local AI installation — approval plan

> Create `<run_dir>/APPROVAL_PLAN.md` after the model, quantization and harness targets are selected. Bind it to run ID and plan/manifest revisions. It is a proposal until the user approves the stated scope.

> Aim for 500–800 authored words plus a compact accelerator-disposition table and linked `ARTIFACT_MANIFEST.json`. Generate exact artifact metadata from authoritative sources, validate it, and reference it here; do not copy all hashes/shards into several reports. All mandatory checks and material choices remain required. Do not compress prose by removing spaces.

- **User-selected checkpoint and selection evidence:** TO_VERIFY
- **Run ID / plan revision / manifest revision and immutable snapshot digest:** TO_VERIFY
- **Selected quantization:** [exact artifact label, plain-language precision and user's choice]
- **Why this quantization:** [link the guide or coverage fallback and each compared publisher/artifact; name the applicable hardware-tier default, the recommendation and the user's choice. If recommending another build, give the concrete constraint or matched evidence. Distinguish download size, working memory and task quality.]
- **Main practical limitation/uncertainty:** TO_VERIFY

### Scope for approval

- **Main model artifact (Hugging Face URL, quantization, size):** TO_VERIFY
- **Exact manifest / validation:** [link ARTIFACT_MANIFEST.json; schema and semantic checks from references/artifact-manifest.md; immutable sources, files/roles, integer byte totals, integrity evidence, provenance, runtime policy]. Actual checks go in DOWNLOAD_VERIFICATION.json; metadata is not downloaded-file verification.
- **Expected download total and storage needed:** TO_VERIFY
- **Installer’s engine choice:** [recommended serving engine and reason; strongest distinct engine for the selected files/hardware/apps, or bounded search if none found. Give that engine its own row, including when excluded or unresolved. Then list worthwhile accelerator variants.]
- **Image input (supported natively / via companion file URL, revision, size / not supported; user's choice):** TO_VERIFY
- **Recommended technical plan:** [baseline plus up to two engine/accelerator configurations in total. Name each trial and its extra bytes/time; give the combined download counting shared files once, peak working storage, and the same-task criteria the installer will use to select the winner.]
- **Runtime update authorization:** [PINNED exact revision/digest, or BOUNDED_CHANNEL exact source/channel/inclusive version bounds/permitted changes/caps; no implied upgrade permission]
- **Detected harness inventory and selected targets:** [App or CLI, edition/version, interface, and selection evidence. Name exactly what “all” covers.]
- **Integration per selected target:** [Model selector or launch command, config paths and scope, shared effects, verification, rollback, and any unresolved support.]
- **System changes:** Paths/config keys to be added or edited, owned services, backups; preserve defaults
- **Proposed starting context and reply:** [exact model-card section/link; distinguish a publisher-recommended split from the installer’s workload estimate. Show total − separate reserve, usable input + reply, resulting input:reply ratio and reply share of that combined budget. Explain the chosen share and any clamp. A smaller smoke-request cap belongs separately.]
- **Core tests and budget:** [integration, bounded coding/thinking/acceleration/memory checks; search for the largest fast context and boundary refinement or documented exception, plus affected final-profile compaction/default revalidation; error/cancellation, Sokoban launch and report; estimated cost and finishing reserve]
- **Optional exploration / explicitly promised comparisons:** [prioritized experiments, workload benefit, estimated cost and remaining allowance; not an absolute-context search]
- **Partial/failure branch:** [feature limitations preserved; no safe usable profile → failed/blocked handoff; core over-budget → specific extra-time or partial-continuation decision]
- **Hardware fit:** [resident weights + touched SSD-backed pages + context/cache, buffers, drafts and OS allowance; estimated range, remaining headroom and assumptions]. For large tables, record mapped size separately, tensor breakdown source, backend/build support and how residency will be tested after approval. Show open-app usage separately as a conditional trade-off.
- **Expected generation speed and main uncertainty:** [rough output tokens/s at useful coding input (~16–32K); source observations/actual input lengths, extrapolation assumptions and confidence; known slowdowns].
- **Speed evidence class:** [SUPPORTED / PLAUSIBLE / BELOW TARGET / UNKNOWN for the selected profile under `references/installation-approval.md`; any change since selection].
- **Coding-quality evidence:** [one-line conclusion/caveat and link to existing discovery evidence; brief new lookup only for preselection or a material gap].
- **Exception, if applicable:** [fallback / user-requested known-slow or unknown alternative / preselection; exact request and disclosed limitation]. Forecasts and published coding scores are not local measured passes.
- **Permission/paid/shared/managed-device issues:** TO_VERIFY
- **Action awaiting approval:** “Approve this plan to install [selected quant] for [selected targets]?” Include download/storage totals, changes, tests and image choice. A changed quant or target set requires approval of the revised scope.
- **Approval received (timestamp and exact user approval):** NONE
- **Material changes after approval:** Require a new narrowly scoped approval before executing

| Complete configuration (runtime/build, accelerator/companion, cache/placement) | Source and applicability to selected quant, hardware and required features | Decision and evidence | Included artifact/policy IDs, extra bytes and test time |
| --- | --- | --- | --- |
| Baseline | | Include: baseline test | |
| Distinct engine (repeat for each credible lead, including engines named in another app’s release notes) | Link the source that surfaced it and its own publisher’s exact-file/hardware/feature check; state any gap | Include, exclude with a route-specific reason, or unresolved with the missing fact. Identify the strongest viable alternative after checking the rows. | Reuse shared IDs; if outside scope, say so |
