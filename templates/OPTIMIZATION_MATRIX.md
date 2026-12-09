# Optimization matrix

> Save as `installation/OPTIMIZATION_MATRIX.md` before tuning. For each category preserve exact configured/effective values, concrete alternatives, predeclared keep/revert criteria, results with task provenance, evidence links and reasons for omissions. A label alone is insufficient to close a material untested option.

| Category | Baseline / effective value | Concrete alternatives and compatibility | Same-task test and keep/revert criterion | Measurement / safety evidence | Decision, status and remaining uncertainty |
| --- | --- | --- | --- | --- | --- |
| Weights/backend and runtime build | | | | | UNVERIFIED |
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
