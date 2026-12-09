# Local AI Installer

Local AI Installer is a **Mac-only** skill that helps you run a coding model locally in the coding agent you already use.

The skill installs and tunes **one model per run**. First you choose a model from a hardware-based shortlist, or name one up front. Open apps are shown as a memory trade-off; you decide what else to keep running. Only after your choice does the skill prepare a download plan. It names the recommended quantization (compressed version), explains why, and lets you change it before approving installation. It then tests the approved model on real coding tasks.

The skill is intended for system-wide installation. That part is still in development. This repository contains the [skill definition](SKILL.md), its [phase guides](references/), and the [blank templates](templates/) used to record installation and test results.

## Research and tuning time limits

A run has a **180-minute active-work limit**, starting when the skill inspects your Mac. Downloads and idle waits for approval or access do not count. Model generation and tests count even in the background; overlapping work counts only once.

- **Model research:** The skill aims to finish discovery in **12–15 minutes** and stops searching at **20 minutes**, noting any gaps in its recommendation. If you have already chosen a model, it skips the broad search and checks that model’s compatibility instead.
- **Tuning:** Research, setup, integration, tuning, and project tests **share the first 140 active minutes**. There is no separate 140-minute allowance for tuning.
- **Final checks:** The last **40 minutes** are reserved for the Sokoban test (up to **30 minutes**, including repairs, verification, and launch) and the handoff report (up to **10 minutes**).

The skill can finish early. If it needs more time to complete the evaluation, it asks you to approve a specific additional allowance before exceeding a limit. See the [time-budget rules](references/operations.md) for details.

## Acknowledgments

[Dmitry Ryabkov’s `local-ai-mac` guide](https://github.com/dmitryryabkov/local-ai-mac) was the inspiration and starting point for this skill.
