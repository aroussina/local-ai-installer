# Choose a coding model

Use only for an open model choice. Start with the hardware and workspace inventory from [Discovery](discovery.md). Work read-only under the shared [discovery clock](operations.md#active-time-and-budget); the aim is a decision, not an exhaustive catalog.

## Find candidates that could change the decision

- Start on Hugging Face, the required source for weights. Run three small query groups (normally at most two queries each): established coding/tool models without an age limit; releases from the last 30 days and days 31–90; and efficient local, sparse/hybrid and tool-capable models without developer names. Include capable general-purpose models. Trending rank, downloads and “Coder” branding are discovery aids, not quality evidence.
- Screen about 8–10 plausible checkpoints across at least four independent lineages when available. Group conversions of the same checkpoint; materially different checkpoints within a lineage remain eligible. Include user-named contenders and reported hardware limitations, distinguishing supplied observations from installer measurements. Resolve ambiguous names with a targeted lookup; ask only when the ambiguity matters.
- Check for strong omissions: older coders, recent originals hidden by conversion uploads, and competitive sparse/hybrid models near the machine's memory limit. Search by architecture and active parameters as well as by coding terms. Use one focused announcement search if needed for release coverage; confirm the weights on Hugging Face. For a failed repo or file lookup use the repository-search or tree API, not guessed URLs.
- Batch independent checks. Use structured metadata, short excerpts and targeted file lists. Normally use at most six focused web queries before choice, separate from the HF queries and the completion pass below. Count queries, not tool calls. Record a decision-changing gap before expanding. Reuse shared leaderboard data, one original card and one principal hardware source per finalist. Deepen the leader and strongest challenger only for uncertainties that could change the choice; at most one further decision-relevant challenger.

## Establish fit and forecast speed

Evaluate a concrete profile: checkpoint, approximate precision, plausible backend, acceleration, placement, useful input and reply room. Use the inspection's memory budget. Screen confirmed inaccessible, incompatible or unsafe profiles out. Do not silently use extreme compression to claim fit.

**Before ruling out a competitive model**, record the exact artifact and disk size that raised concern. Check a relevant alternate precision, backend or documented placement mode (or the evidence that none was found). Estimate resident weights, mapped pages, cache, work buffers and OS/app headroom at useful input. For sparse/hybrid models record total and active parameters separately. A published component breakdown plus documented selective placement or an applicable measured working set can support a plausible fit. Generic memory mapping does not prove SSD-backed rows stay out of accelerator memory. Show both scenarios if unresolved; do not call the checkpoint infeasible while a credible path remains.

Seek numerical speed evidence for the strongest plausible path, particularly for sparse contenders, large dense models on bandwidth-limited hardware, and candidates with contrary observations. Match placement, precision, backend, acceleration, machine and **actual** input; fully resident measurements do not measure SSD-backed operation. If a targeted lookup finds nothing, record that rather than inferring speed from size, active parameters or generic acceleration support.

Aim for **≥20 accepted output tokens/s at roughly 16–32K actual input**. Count generated reasoning, tool arguments and final text per generation second; exclude prompt processing, tool execution/results, rejected drafts and aggregate concurrency. Record source accounting limitations and cold prompt-processing delay separately. Use the closest evidence: A = exact machine/profile/context; B = same machine, different configuration; C = comparable hardware with differences identified; D = short-context, incomplete or publisher-only. One relevant measurement can support a forecast. Do not require certification at two exact input lengths.

| Speed evidence | Interpretation |
| --- | --- |
| SUPPORTED | Applicable same-Mac/profile measurements support the target at representative input. Disclose slowdown; this is not an installer-measured pass. |
| PLAUSIBLE | A numerical source supports responsiveness with an explained extrapolation (e.g. shorter input, a compatible predecessor or different hardware). Show a broad range and why; neither its midpoint nor its lower bound is a guaranteed speed. |
| BELOW TARGET | Best applicable evidence indicates ordinary coding is generally too slow, e.g. 7–15 tokens/s, with no supported remedy. An isolated dip at long input is not sufficient. |
| UNKNOWN | No positive numerical basis after a targeted lookup, or material conflicts cannot be resolved. Do not invent a range. |

## Compare coding evidence

For each finalist, record a concrete repository-coding result or evaluation with its limitations. Check these sources in order:

1. [Official SWE-bench](https://www.swebench.com/): prefer Verified with the same agent setup. Check the exact checkpoint, subset, percent resolved and linked evaluation metadata.
2. [Official Terminal-Bench](https://www.tbench.ai/leaderboard): use for missing/complementary comparisons. Match benchmark version and comparable agent/budget; it also includes non-coding terminal work.
3. Original developer cards or technical reports, normally linked from the original Hugging Face repository. Label results **developer-reported**; third-party copies are not independent validation. Missing leaderboard coverage isn't a zero.

Normally use two shared leaderboard views and one original report per finalist. For an empty dynamic leaderboard try one targeted official data/browser extraction, then use the fallback. Inspect an image-only score figure when relevant. Do not require an account or run a benchmark suite.

Record benchmark/version/subset, metric, harness, reasoning, attempts/pass@k, token/time budget and precision where disclosed; include source URL/date and comparability. Use UNKNOWN for missing fields. Do not average incompatible suites, treat a predecessor as the same checkpoint, or infer local quantized performance or task time from cloud scores. Tool syntax success is not repository-task success. If there is no matched comparison or evidence conflicts, mark **quality comparison unresolved** and explain the provisional recommendation.

## Rank and complete the shortlist

Rank practical SUPPORTED/PLAUSIBLE profiles by credible coding success and time to a correct result, including repairs. Extra decode speed, integration effort and freshness are secondary; stronger coding evidence can outweigh higher speed confidence. Compare the leader once against the strongest coding challenger and, if decision-relevant, an independent-lineage or speed/headroom challenger. Rerank on evidence, not familiarity.

**Target five distinct checkpoints.** For an empty slot, first revisit omitted eligible candidates; a fourth or fifth option need not beat the leader. If still short, use one bounded completion pass (up to two targeted queries plus brief evidence checks); reuse an earlier omission search if it covers the gap. Do not pad the list with duplicate precisions, known-slow models or unsupported guesses. With five rows, name the strongest omitted checkpoint and best plausible profile; check any proposed exclusion for fit or speed as above, compare it with fifth place, and replace or disclose the unresolved contender as appropriate.

Record `target=5`, presented count and completion outcome. Before presenting fewer, document a genuine feasibility/evidence shortage or the allocated shortlist deadline, specific blockers and uncompleted checks. Preserve the audit reserve. If no safe standard candidate exists, offer at most one safe BELOW TARGET/UNKNOWN fallback with that label, or explain why none exists. Otherwise include such a candidate only if specifically requested, labelled **user-requested exception**. “More options” alone is not that request. Stop once coverage and ranking are defensible; reopen for material new evidence or requested alternatives within the same budget.

## Present the model decision

Verify original release dates for finalists only. Use at most two focused date checks each, preferring original announcements or checkpoint history. If the day is unknown, give the supported month or “Available on Hugging Face by [date]”; conversion upload dates are not original releases.

Keep one linked discovery ledger (target 600–900 authored words): model, why choose it, main drawback, release, speed forecast, fit on this computer, technical evidence, Hugging Face artifact/size. Include actual measured lengths versus extrapolation, backend and residency assumptions, input types/vision companion, sources, exceptions, brief exclusions and the leader/displacement decision. Reuse that evidence rather than writing separate profiles.

When a source identifies a promising setup on comparable hardware, keep its link and the configuration that produced the result (runtime, accelerator/companion, cache and placement where known) in the model’s ledger row. Note differences such as quant or input length. Carry that lead into the selected-model audit even if it wasn't used for the headline speed estimate; defer the build and integrity checks until then.

Use the [model shortlist template](../templates/MODEL_SHORTLIST.md) **in chat**, before asking for the model choice. Lead with the recommendation and its main limitation; say “as a provisional trial” when appropriate. For each model, put the actual published coding result used in the decision in **that model’s row**, with benchmark version/subset, score, metric and a link to the source row or report. Prefer a shared comparable result across finalists; include a second result only if it materially influenced the ranking. Label developer-reported scores. If a number is unavailable for that checkpoint, say so rather than borrowing a related model’s score or treating missing coverage as zero.

Keep the cells brief. Explain material comparability limits once below the table; do not imply that different suites or harnesses are head-to-head tests. Keep local speed forecasts in the speed column and disclose context slowdown. Record `WAITING_FOR_MODEL_SELECTION`, ask **which checkpoint to plan for**, and stop. No artifact audit, installation plan, quant question or harness question for a provisional winner.
