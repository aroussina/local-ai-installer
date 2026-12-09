# Proposed local AI installation — approval plan

> Save as `installation/APPROVAL_PLAN.md` before the **first** approval request. Explain the decision to a nontechnical user; retain the exact technical scope here. **Proposal, not consent** until the user expressly approves it.

- **Recommended exact model/checkpoint:** TO_VERIFY
- **Why this is the one recommended option:** TO_VERIFY
- **Main practical limitation/uncertainty:** TO_VERIFY

### Shortlist for chat (open selection only)

| Model (rank, developer) | Why choose it? | Main trade-off | Released | Estimated generation speed (output tokens/s) | Expected experience on your Mac |
|---|---|---|---|---|---|
| [One row per finalist] | | | | [~low–high; rough, unverified unless measured on this Mac] | |

Basis for each range: [closest measurement or extrapolation; hardware, compressed version, backend/acceleration and actual input length relative to the 16–32K target].

### Scope for approval

- **Main model artifact (Hugging Face URL, revision, quantization, size):** TO_VERIFY
- **Expected download total and storage needed:** TO_VERIFY
- **Companion accelerator(s) considered (asset URL/build/size and whether included):** TO_VERIFY
- **Image input (supported natively / via companion file URL, revision, size / not supported; user's choice):** TO_VERIFY
- **Selected or optional runtime/build and reason:** TO_VERIFY
- **Detected coding harness / how model will appear:** TO_VERIFY
- **System changes:** Paths/config keys to be added or edited, owned services, backups; preserve defaults
- **Tests in scope:** Ordinary-project integration, safe tuning, real compaction, Sokoban, report
- **Expected RAM under normal desktop load:** [resident weights + touched pages of SSD-backed tables + context/cache, buffers and drafts + OS/apps; estimated range and remaining headroom]. For large tables, record mapped size separately, tensor breakdown source, verified backend/build support and how residency will be tested after approval.
- **Expected generation speed and main uncertainty:** [approximate output tokens/s at representative input; basis and confidence].
- **Permission/paid/shared/managed-device issues:** TO_VERIFY
- **Action awaiting approval:** Exact requested scope; do not download or change system until approved
- **Approval received (timestamp and exact user approval):** NONE
- **Material changes after approval:** Require a new narrowly scoped approval before executing
