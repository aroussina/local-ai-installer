# Proposed local AI installation — approval plan

> Create `<run_dir>/APPROVAL_PLAN.md` only after model selection and resolution of the harness targets. Bind it to run ID and plan/manifest revisions. It is a proposal until the user approves the stated scope.

> Aim for 500–800 authored words plus a compact accelerator-disposition table and linked `ARTIFACT_MANIFEST.json`. Generate exact artifact metadata from authoritative sources, validate it, and reference it here; do not copy all hashes/shards into several reports. All mandatory checks and material choices remain required. Do not compress prose by removing spaces.

- **User-selected checkpoint and selection evidence:** TO_VERIFY
- **Run ID / plan revision / manifest revision and immutable snapshot digest:** TO_VERIFY
- **Recommended quantization:** [exact artifact label and plain-language precision]
- **Why this quantization:** [expected coding quality, resident memory at useful context, speed uncertainty and download size versus a plausible alternative]
- **Main practical limitation/uncertainty:** TO_VERIFY

### Scope for approval

- **Main model artifact (Hugging Face URL, quantization, size):** TO_VERIFY
- **Exact manifest / validation:** [link ARTIFACT_MANIFEST.json; schema and semantic checks from references/artifact-manifest.md; immutable sources, files/roles, integer byte totals, integrity evidence, provenance, runtime policy]. Actual checks go in DOWNLOAD_VERIFICATION.json; metadata is not downloaded-file verification.
- **Expected download total and storage needed:** TO_VERIFY
- **Companion accelerator(s) considered (asset URL/build/size and whether included):** TO_VERIFY
- **Image input (supported natively / via companion file URL, revision, size / not supported; user's choice):** TO_VERIFY
- **Selected or optional runtime/build and reason:** TO_VERIFY
- **Runtime update authorization:** [PINNED exact revision/digest, or BOUNDED_CHANNEL exact source/channel/inclusive version bounds/permitted changes/caps; no implied upgrade permission]
- **Detected harness inventory and selected targets:** [App or CLI, edition/version, interface, and selection evidence. Name exactly what “all” covers.]
- **Integration per selected target:** [Model selector or launch command, config paths and scope, shared effects, verification, rollback, and any unresolved support.]
- **System changes:** Paths/config keys to be added or edited, owned services, backups; preserve defaults
- **Core tests and budget:** [integration, bounded coding/thinking/acceleration/memory checks; search for the largest fast context and boundary refinement or documented exception, plus affected final-profile compaction/default revalidation; error/cancellation, Sokoban launch and report; estimated cost and finishing reserve]
- **Optional exploration / explicitly promised comparisons:** [prioritized experiments, workload benefit, estimated cost and remaining allowance; not an absolute-context search]
- **Partial/failure branch:** [feature limitations preserved; no safe usable profile → failed/blocked handoff; core over-budget → specific extra-time or partial-continuation decision]
- **Hardware fit:** [resident weights + touched SSD-backed pages + context/cache, buffers, drafts and OS allowance; estimated range, remaining headroom and assumptions]. For large tables, record mapped size separately, tensor breakdown source, backend/build support and how residency will be tested after approval. Show open-app usage separately as a conditional trade-off.
- **Expected generation speed and main uncertainty:** [rough output tokens/s at useful coding input (~16–32K); source observations/actual input lengths, extrapolation assumptions and confidence; known slowdowns].
- **Speed evidence class:** [SUPPORTED / PLAUSIBLE / BELOW TARGET / UNKNOWN under discovery.md; any change since selection]. PLAUSIBLE is permitted in the standard shortlist; no exact two-point proof required.
- **Coding-quality evidence:** [one-line conclusion/caveat and link to existing discovery evidence; brief new lookup only for preselection or a material gap].
- **Exception, if applicable:** [fallback / user-requested known-slow or unknown alternative / preselection; exact request and disclosed limitation]. Forecasts and published coding scores are not local measured passes.
- **Permission/paid/shared/managed-device issues:** TO_VERIFY
- **Action awaiting approval:** “Approve installation with [quant], or would you like a different quantization?” Include download/storage totals, changes, tests and image choice. Record a revised scope before installing a different quant.
- **Approval received (timestamp and exact user approval):** NONE
- **Material changes after approval:** Require a new narrowly scoped approval before executing
