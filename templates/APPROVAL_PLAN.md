# Proposed local AI installation — approval plan

> Create `installation/APPROVAL_PLAN.md` **only after the user selects the model** and before requesting installation approval. Keep the discovery shortlist in the discovery ledger. This plan is a proposal until the user approves its scope.

- **User-selected checkpoint and selection evidence:** TO_VERIFY
- **Recommended quantization:** [exact artifact label and plain-language precision]
- **Why this quantization:** [expected coding quality, resident memory at useful context, speed uncertainty and download size versus a plausible alternative]
- **Main practical limitation/uncertainty:** TO_VERIFY

### Scope for approval

- **Main model artifact (Hugging Face URL, revision, quantization, size):** TO_VERIFY
- **Expected download total and storage needed:** TO_VERIFY
- **Companion accelerator(s) considered (asset URL/build/size and whether included):** TO_VERIFY
- **Image input (supported natively / via companion file URL, revision, size / not supported; user's choice):** TO_VERIFY
- **Selected or optional runtime/build and reason:** TO_VERIFY
- **Detected coding harness / how model will appear:** TO_VERIFY
- **System changes:** Paths/config keys to be added or edited, owned services, backups; preserve defaults
- **Tests in scope:** Ordinary-project integration, safe tuning, real compaction, Sokoban, report
- **Hardware fit:** [resident weights + touched SSD-backed pages + context/cache, buffers, drafts and OS allowance; estimated range, remaining headroom and assumptions]. For large tables, record mapped size separately, tensor breakdown source, backend/build support and how residency will be tested after approval. Show open-app usage separately as a conditional trade-off.
- **Expected generation speed and main uncertainty:** [approximate output tokens/s at representative input; basis and confidence].
- **Permission/paid/shared/managed-device issues:** TO_VERIFY
- **Action awaiting approval:** “Approve installation with [quant], or would you like a different quantization?” Include download/storage totals, changes, tests and image choice. Record a revised scope before installing a different quant.
- **Approval received (timestamp and exact user approval):** NONE
- **Material changes after approval:** Require a new narrowly scoped approval before executing
