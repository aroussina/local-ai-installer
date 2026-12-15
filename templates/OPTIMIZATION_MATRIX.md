# Optimization matrix

> Save as `<run_dir>/OPTIMIZATION_MATRIX.md` before tuning. Mark each planned experiment CORE, OPTIONAL or EXPLICITLY_APPROVED. Record effective values, criteria, provenance, results and omission reasons. A comparison may complete with a failing alternative; coverage and correctness are different outcomes.

| Category | Baseline / effective value | Concrete alternatives and compatibility | Same-task test and keep/revert criterion | Measurement / safety evidence | Decision, status and remaining uncertainty |
| --- | --- | --- | --- | --- | --- |
| Inference engine and build | Baseline engine, selected weights and features | Approved alternate engine, if any; accelerator/cache per setup | Same harness task, time to correct result including repairs | Feature checks, usable context, speed and memory | Selected engine and reason; untested routes are not measured losses |
| Memory-safety policy | Topology, metric names/units, measured baseline | Derived margins and workload peaks | Byte headroom, observation interval/window, pressure/swap abort criteria | Working-set/cancellation evidence | UNVERIFIED |
| Final-profile speed at representative coding input | Actual input count (~16–32K if safe); quant/backend/acceleration/cache/thinking | Approved profiles | Report ≥20 target result; select for correct-task time and reliability | Accepted tokens / generation time; correctness, task/repair time; evidence link | UNVERIFIED |
| Context-dependent speed comparison, when decision-relevant | Actual shorter/longer inputs; same final profile | Useful context alternatives | Compare practical slowdown; no exact two-point certification gate | Per-length decode, correctness, time and memory | UNVERIFIED; reason if unnecessary/unsafe |
| CORE reply headroom | Model-card guidance, supported efforts and shared C/I/O; reasoning accounting and enclosing limits | Intended vs. final usable-input:reply ratio and derivation; reason for fallback or adjustment | Same substantial write on final limits under test 4; fixed effort once | Per tested effort: effective limits/override, actual input, largest correct uninterrupted response and edit size, time, memory, recovery | UNVERIFIED; per-level results, unresolved cutoffs, untested levels/headroom |
| CORE largest fast context | Starting and candidate C/O/I/R_extra/U, operating budgets, predeclared speed and safety criteria, resolution, trial and revalidation cost | Expand usable input and refine the passing/failing range, including fixed/managed windows | Same-input coding and near-limit rewrite, throughputs and working-set safety | Actual inputs and per-candidate results, largest pass, rejection or verified limit, final compaction | UNVERIFIED. Record an open range and PARTIAL coverage if the boundary could not be established. |
| GPU/attention/operator placement | | | | | UNVERIFIED |
| Batch/scheduling/concurrency | | | | | UNVERIFIED |
| Context/output/cache | | | | | UNVERIFIED |
| Thinking level (one row per tested level or budget) | Requested / effective effort; C/I/O | Other supported levels; reasons for omissions | Same prompt, clean fixture, time checkpoint and independent checks | First write; first-pass correctness; finish/truncations; tokens and decode t/s; elapsed; repairs and added time | Everyday default or alternative, evidence and limits |
| Acceleration: external drafter / native head / other | | | | | UNVERIFIED |
| Harness settings and ordinary-project behavior (per selected target) | | | | | UNVERIFIED |
| Genuine automatic compaction / rebuild | | | | | UNVERIFIED |
| Everyday memory, stop/restart/cancel | | | | | UNVERIFIED |
| Optimized code correctness / complete tool calls | | | | | UNVERIFIED |

**Valid dispositions:** PASS, FAIL, PARTIAL, UNVERIFIED, UNSUPPORTED, BLOCKED, INCOMPATIBLE, UNSAFE, APPROVAL-BLOCKED, LOW-VALUE, BUDGET-LIMITED (choose as relevant; explain each). Unsupported and low-value require **positive scoped evidence**, not merely an unsuccessful startup or no result in the main repository. Record active-time cost for skipped material checks.

**Speed assessment:** PASS / FAIL / UNVERIFIED against ≥20 per tested input length under optimization test 1. Record coverage and slowdowns separately; no universal speed verdict from one length. Forecasts cannot count as measured passes. Missing exact 16K/32K coverage alone does not fail installation or completed optimization checks.

**Core coverage:** [PASS / PARTIAL / BLOCKED / UNVERIFIED. List checks performed or positively unsupported separately from their outcomes. Record the largest passing context and established bound or explain the unresolved range. An incomplete required search remains PARTIAL.]

**Optional coverage:** [performed and unrun experiments, scope/cost rationale; no implied exhaustive optimization].

**Context evidence:** [effective C/O/I/R_extra/U and compaction trigger, tested windows and actual inputs, largest pass and nearest rejection or verified limit, refinement resolution, unresolved range and next test].

**Final reply share:** [effective O / final total C = __%. Below 25%: link the matched same-C trials at the proposed and quarter-window allowances; name the measured benefit and cost of retaining the smaller split, or record the blocker and PARTIAL sizing coverage. Include any later acceptance-task cutoff.]

**Sizing verdict:** [link the run-generated verifier, its output and the underlying trial records; identify any unresolved input boundary, cutoff or comparison].
