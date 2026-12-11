# Optimization matrix

> Save as `<run_dir>/OPTIMIZATION_MATRIX.md` before tuning. Mark each planned experiment CORE, OPTIONAL or EXPLICITLY_APPROVED. Record effective values, criteria, provenance, results and omission reasons. A comparison may complete with a failing alternative; coverage and correctness are different outcomes.

| Category | Baseline / effective value | Concrete alternatives and compatibility | Same-task test and keep/revert criterion | Measurement / safety evidence | Decision, status and remaining uncertainty |
| --- | --- | --- | --- | --- | --- |
| Weights/backend and runtime build | | | | | UNVERIFIED |
| Memory-safety policy | Topology, metric names/units, measured baseline | Derived margins and workload peaks | Byte headroom, observation interval/window, pressure/swap abort criteria | Working-set/cancellation evidence | UNVERIFIED |
| Final-profile speed at representative coding input | Actual input count (~16–32K if safe); quant/backend/acceleration/cache/thinking | Approved profiles | Report ≥20 target result; select for correct-task time and reliability | Accepted tokens / generation time; correctness, task/repair time; evidence link | UNVERIFIED |
| Context-dependent speed comparison, when decision-relevant | Actual shorter/longer inputs; same final profile | Useful context alternatives | Compare practical slowdown; no exact two-point certification gate | Per-length decode, correctness, time and memory | UNVERIFIED; reason if unnecessary/unsafe |
| CORE required larger-context profile comparison | Starting/candidate C/O/I/R_extra/U and operating input budgets; meaningful increase in working input; planned full test/revalidation cost | Derive next step from detected model/runtime/harness/resource limits; fixed/managed windows need no invented control | Common-input coding regression check when settings change, plus added-capacity fill/recall, complete output and safety; select for utility, not largest C | Configured windows/operating budgets and actual inputs, reading/decode/task time, correctness, memory, final compaction | UNVERIFIED; exact evidence-backed exception or blocker if unrun; initial success alone cannot close gate |
| GPU/attention/operator placement | | | | | UNVERIFIED |
| Batch/scheduling/concurrency | | | | | UNVERIFIED |
| Context/output/cache | | | | | UNVERIFIED |
| Thinking level (one row per tested level or budget) | Requested / effective effort; C/I/O | Other supported levels; reasons for omissions | Same prompt, clean fixture, time checkpoint and independent checks | First write; first-pass correctness; finish/truncations; tokens and decode t/s; elapsed; repairs and added time | Everyday default or alternative, evidence and limits |
| Acceleration: external drafter / native head / other | | | | | UNVERIFIED |
| Harness settings and ordinary-project behavior | | | | | UNVERIFIED |
| Genuine automatic compaction / rebuild | | | | | UNVERIFIED |
| Everyday memory, stop/restart/cancel | | | | | UNVERIFIED |
| Optimized code correctness / complete tool calls | | | | | UNVERIFIED |

**Valid dispositions:** PASS, FAIL, PARTIAL, UNVERIFIED, UNSUPPORTED, INCOMPATIBLE, UNSAFE, APPROVAL-BLOCKED, LOW-VALUE, BUDGET-LIMITED (choose as relevant; explain each). Unsupported and low-value require **positive scoped evidence**, not merely an unsuccessful startup or no result in the main repository. Record active-time cost for skipped material checks.

**Speed assessment:** PASS / FAIL / UNVERIFIED against ≥20 per tested input length under optimization test 1. Record coverage and slowdowns separately; no universal speed verdict from one length. Forecasts cannot count as measured passes. Missing exact 16K/32K coverage alone does not fail installation or completed optimization checks.

**Core coverage:** [PASS / PARTIAL / BLOCKED / UNVERIFIED; list applicable checks performed or positively unsupported, distinct from their functional results; required larger-context comparison or exact exception. Unrun access/budget/support-evidence blockers remain PARTIAL].

**Optional coverage:** [performed and unrun experiments, scope/cost rationale; no implied exhaustive optimization].

**Context evidence:** [effective C/O/I/R_extra/U and compaction trigger; compared configured windows versus largest actual inputs; candidate's added capacity exercised; selected window and measured reason; concrete exception/blocker if unrun; larger untested windows are not a measured ceiling].
