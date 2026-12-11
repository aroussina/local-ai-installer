# Local AI Installer

Local AI Installer is a **Mac-only** skill that helps you run a coding model locally in the coding agent you already use.

The skill installs and tunes **one model per run**. First you choose a model from a hardware-based shortlist, or name one up front. Open apps are shown as a memory trade-off; you decide what else to keep running. Only after your choice does the skill prepare a download plan. It names the recommended quantization (compressed version), explains why, and lets you change it before approving installation. It then tests the approved model on real coding tasks.

**Selection balances practical speed and coding quality.** The skill aims for **20+ output tokens/second at roughly 16–32K input**, using the closest available Mac benchmarks and labelled extrapolations. A plausible 18–30 estimate can stay on the shortlist; a clearly slow 7–15 profile normally cannot. Exact-machine certification at two input lengths is not required before installation. Published evidence and locally measured results remain separate.

**Coding benchmarks have named starting points:** [official SWE-bench](https://www.swebench.com/) (prefer a common-harness Verified comparison), then [official Terminal-Bench](https://www.tbench.ai/leaderboard), then original developer reports if coverage is missing. Among responsive candidates, coding success and time to correct results take priority over extra tokens/s. Missing entries do not disqualify a model; provisional recommendations explain uncertainty.

**Expect five ranked model choices.** All five get a brief evidence check; the top contenders get deeper comparison. Fourth and fifth choices can be useful without outperforming the leaders. Before presenting fewer, the skill must review omitted candidates and make a bounded completion pass, then explain any genuine evidence, feasibility or time-budget shortfall. Different compressed copies of one checkpoint do not count as separate choices.

The skill is intended for system-wide installation. That part is still in development. This repository contains the [skill definition](SKILL.md), its [phase guides](references/), and the [blank templates](templates/) used to record installation and test results.

The installer detects the Mac's processor, compute backends, memory topology, runtime and coding harness. Context and reply limits come from supported capabilities and measured workload needs. The starting context is provisional: core tuning includes one meaningfully larger usable-input comparison when supported, safe and affordable, or a concrete documented exception. More room for coding work is itself a benefit; initial success alone does not waive testing. The handoff lists tested windows, actual input coverage, the selected window and its reason, and larger untested profiles. The largest window need not win; this is not an absolute-maximum search.

Each evaluation has its own directory under the selected workspace's `installation/runs/`, with explicit ownership and approval revisions. A new thread does not silently inherit another run's installation approval. Exact artifact metadata and observed verification have separate validated records.

## Research and tuning time limits

A run has a **180-minute active-work limit**, starting when the skill inspects your Mac. Downloads and idle waits for approval or access do not count. Model generation and tests count even in the background; overlapping work counts only once.

- **Model research:** Aim for **5–7 active minutes to the five-model shortlist**, then **3–5 additional minutes to audit the chosen model and prepare approval**. These include inspection and writing; user reply waits are excluded. Both stages share a **20-minute ceiling**. Short evidence summaries and a generated artifact manifest reduce paperwork. A preselected model skips the shortlist, not its compatibility/integrity audit.
- **Tuning:** Research, setup, integration and the bounded core evaluation **share the first 140 active minutes**. Reserve time for the required larger-context comparison and final-profile revalidation before optional work. Further context expansion and extra configuration exploration use only allowance left after core work and reserves; a promising optional alternative does not automatically trigger extra time.
- **Final checks:** The last **40 minutes** are reserved for Sokoban (up to **30 minutes**, including repairs, verification and the user-facing launch) and reporting (up to **10 minutes**). Handoff reuses the verified game server; any necessary game revalidation still uses the original game clock.

The skill can finish early. If it needs more time to complete the evaluation, it asks you to approve a specific additional allowance before exceeding a limit. See the [time-budget rules](references/operations.md) for details.

## Acknowledgments

[Dmitry Ryabkov’s `local-ai-mac` guide](https://github.com/dmitryryabkov/local-ai-mac) was the inspiration and starting point for this skill.
