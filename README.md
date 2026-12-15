# Local AI Installer

Local AI Installer helps you choose a coding model for your Mac, run it in the coding agent you already use, and check how well it works on your hardware. It installs and tunes **one model per run**.

**Recommended model for running the installer:** In your coding agent, select **Astra** or **Claude Opus 5.5** at **High effort** for best results. You can use another model of comparable or greater capability. This model researches, installs, and tests the local model you choose later.

The skill instructs your coding agent to track **180 minutes of active work**, starting with the first hardware check. At the limit, the agent must pause and get your approval for a specific amount of extra time before continuing. This is a rule the agent follows, not a system timer that shuts down your Mac or the model. See the [time budget](#time-budget) for what counts.

## How it works in a nutshell

1. Ask your agent to install the skill or follow `SKILL.md` from a copy of the repository.
2. Choose a model from the shortlist. The installer finds models on [Hugging Face](https://huggingface.co/models) that fit your Mac’s hardware and ranks them using published [SWE-bench](https://www.swebench.com/) and [Terminal-Bench](https://www.tbench.ai/leaderboard) results.
3. Choose a [compressed build (quantization)](#how-it-recommends-a-quantization). The installer uses Unsloth’s guidance to explain the trade-off between quality and memory use.
4. Choose which coding apps should use the model. The installer lists the apps it found on your Mac; you can select one or several.
5. Review and approve the installer’s plan. It recommends an inference engine (the software that runs your model) and, when there’s a promising alternative, tests both on the same coding task and keeps the better setup.
6. Open your project in the coding app you selected in step 4 and choose the installed model by the name in your handoff report.
7. The agent saves the plan, test results, and handoff report in `installation/runs/<run-id>/` in your workspace. If Sokoban passes, the report includes a link to play it.

## Two ways to use it

Start with a working coding agent on your Mac. That agent runs the installer; you choose which coding apps or command-line tools (your *harnesses*) should use the model afterward. The installer checks each selected harness separately. Setup needs internet access for research and downloads, and browser access to verify the game.

### Install it as a skill

**Tell your coding agent:**

> Install the skill from https://github.com/aroussina/local-ai-installer for my user account so I can use it in any project with this coding agent. Let me know when the skill is available.

Then, in the workspace where you want the results, say **“Install local AI on this Mac.”**

**Terminal alternative:** With Node.js 22.20 or later, use the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add aroussina/local-ai-installer --skill local-ai-installer -a codex claude-code opencode -g
```

List only the agents you use after `-a`. Omit `-g` to install in the current project only. To try an unpublished checkout, use its local directory path in place of `aroussina/local-ai-installer`.

### Copy or clone the repository

**Tell your coding agent:**

> Clone https://github.com/aroussina/local-ai-installer into this workspace, then follow `local-ai-installer/SKILL.md` to install local AI on this Mac.

If you already copied the repository, open your agent in that folder and say **“Follow `SKILL.md` to install local AI on this Mac.”**

**Terminal alternative:**

```sh
git clone https://github.com/aroussina/local-ai-installer.git
cd local-ai-installer
```

Then use the same “Follow `SKILL.md`” prompt in that folder. This works without registering the skill. Keep [`SKILL.md`](SKILL.md), [`references/`](references/), and [`templates/`](templates/) together: the skill reads the phase guides and uses the templates to record results.

## How it recommends a model

1. **Check your Mac.** The installer inspects your chip, CPU/GPU support, memory, storage, and installed coding agents. It shows how much room your open apps leave for the model so you can decide what to keep running.
2. **Find models that fit.** It searches [Hugging Face](https://huggingface.co/models) for established and recent coding-capable models with downloadable weights your Mac can run. It uses results from comparable Macs to estimate whether each model can generate **20 or more output tokens per second with roughly 16–32K tokens of input**. Those speeds are forecasts until tested on your machine.
3. **Compare coding results.** It checks [SWE-bench](https://www.swebench.com/) first to see how often a model resolves real repository issues, preferring Verified scores produced with the same agent setup. It checks [Terminal-Bench](https://www.tbench.ai/leaderboard) for success on terminal tasks. If a model is missing from those leaderboards, it looks at the developer’s original model card or technical report and labels the score as developer-reported. Among models likely to be responsive, it favors correct work and time to a working result over raw generation speed.
4. **Choose a model.** Expect five ranked, distinct models when the evidence supports them, or an explanation if fewer qualify. You can also name a model up front and skip the shortlist.

## How it recommends a quantization

A **quantization**, or *quant*, is a build of the same model that stores its weights at lower precision. A smaller build can leave more memory for a long coding session or other apps; the trade-off is how well it preserves the model’s answers.

The installer starts with [Unsloth’s guide for the exact model](https://unsloth.ai/docs/get-started/unsloth-model-catalog). If the guide recommends a build for your hardware tier, that’s the default. The installer names the publisher and links the Hugging Face files for each build it compares. It recommends an alternative when the default won’t fit your workload, lacks a feature or runtime you need, or comparable tests show a meaningful advantage. A speed result for the alternative alone isn’t a head-to-head comparison. If Unsloth has no applicable recommendation, the installer uses the developer’s or converter’s evidence and explains what’s uncertain.

The recommendation names the exact build, links its source, and explains what would make the alternative a better fit. The installer checks the download size on Hugging Face separately from the memory needed for the weights, conversation, reply, and open apps. You choose the build first, then the coding apps. Downloads wait for your approval of the installation plan.

## How tuning works

The installer gives the selected model a file-editing task and a harder coding problem through your coding agent. It checks whether the result works, how long it takes including repairs, how quickly the model generates output, and whether your Mac stays responsive. Where supported, it repeats the same tasks at different reasoning settings and compares ordinary generation with an approved accelerator.

It then tests how much code and conversation the model can use at once (its **context window**). It increases the input while leaving room for a complete reply, checks recall and edits near each limit, and narrows down where speed, correctness, or memory use becomes unacceptable. On the final settings, it checks that a fresh project picks up the defaults and, where supported, that the agent can automatically summarize a long conversation and continue the edit. The report records the largest window that passed on your Mac and which limits remain untested.

## The Sokoban test

Sokoban is a **functional and integration test** of your local setup. The integration check is whether the tuned model can use your coding agent’s tools to build a browser game on your Mac. The functional check is whether that game actually works when played. You can see the result for yourself by opening the same game the installer tested.

Sokoban is a warehouse puzzle: use the arrow keys to push crates onto marked squares. You can push one crate at a time, never pull one, and walls can leave a crate stuck in a corner. Movement, collisions, undo, restart, and level completion can all be checked by playing.

Using the tuned settings, the **local model** builds a playable, two-level browser game in a single `index.html`. The **installer** opens it in a browser, plays both levels, and reports any defects to the local model for repair. If the checks pass, it resets the game and gives you the local URL to play it yourself. The run report under `installation/runs/` in your workspace records playability separately from whether the game finished on time.

## Where to find your model and results

Open your project in a harness where verification passed. Use its model picker or the selection command in the handoff report to switch to the **local model**. Installing the skill does not switch your default model. If the harness needs a separate profile or a manual launch step, the report gives the exact instructions.

The installer creates an `installation/` folder in the workspace you choose. Each run has its own `installation/runs/<run-id>/` directory with the approval plan, measurements, and `HANDOFF_REPORT.md`, including model selection, start/stop, and rollback instructions. These are local records and can contain machine paths and configuration details. This repository ignores its own `/installation/` folder; if you run the skill in another Git repository, add `/installation/` to that project's `.gitignore` to keep its records local too.

## Time budget

The **180 minutes** cover the whole run, including the phase allowances below. The agent excludes time spent solely on a file transfer or waiting for your choice, approval, or access. Work done during a download still counts, as do generation and tests running in the background. Overlapping work counts once, so wall-clock time may exceed three hours without exceeding the active-work limit.

| Task | Active time |
| --- | --- |
| Inspect the Mac, research candidates, and present the shortlist | Target **5–7 minutes**. |
| Check the chosen model’s files and prepare the approval plan | Target **3–5 more minutes**. Both research tasks share a **20-minute ceiling**; the installer initially reserves at least five of those minutes for this check. |
| Install, connect the coding agents, and tune the model | Uses the **remainder of the first 140 minutes**, after research. Installation and tuning share this time; neither has a separate fixed limit. |
| Build, repair, verify, and launch Sokoban | Up to **30 minutes** total, including retries and browser testing. |
| Write the handoff report | Up to **10 minutes**. |

The run can finish early. If required tuning would cut into the final 40 minutes, the installer asks whether to spend a specific amount of extra time or proceed with the safe remaining checks and report what it skipped. If the game is incomplete at its deadline, it stops and asks before continuing. See the [time-budget rules](references/operations.md) for details.

## Example: installing a model in OpenCode Desktop

The examples come from installation sessions on the same M3 Pro Mac with 36 GiB of memory. The approval and handoff below are from the same run. The shortlist speeds are estimates; the handoff speeds are measurements from that Mac.

### 1. Model recommendation

The installer compared five models and recommended Qwen4 as a first trial for multi-file edits and screenshot review. [Open the shortlist screenshot](./assets/examples/model-recommendation.png).

![Five ranked models with estimated speeds, memory trade-offs, and coding strengths.](./assets/examples/model-recommendation.png)

### 2. Choose the quantization

The agent compared **UD-IQ4_XS** with **UD-Q4_K_XL**, the larger build recommended in [Unsloth’s Qwen4 guide](https://unsloth.ai/docs/models/qwen4) for 32 GB-class Macs. It recommended the smaller build to leave room for other apps, and the user accepted. [Open the quantization screenshot](./assets/examples/quant-selection.png).

![The agent compares downloads and estimated memory for two Unsloth builds; the user accepts UD-IQ4_XS.](./assets/examples/quant-selection.png)

### 3. Choose which coding harness to update

The agent asked **“Which apps should I connect to Qwen4?”** and explained that OpenCode Desktop and Terminal share settings. The user chose **“OpenCode only”** rather than adding Claude Code or Codex for VS Code. [Open the harness selection screenshot](./assets/examples/harness-selection.png).

![The agent recommends OpenCode Desktop and Terminal, and the user replies “OpenCode only.”](./assets/examples/harness-selection.png)

### 4. Approve the installation plan

The user approved **33.89 GB** of downloads, including screenshot support and a trial of Splash alongside llama.cpp using the same model weights. [Open the approval screenshot](./assets/examples/installation-approval.png).

![The agent proposes comparing llama.cpp and Splash on correct coding tasks, shows the download and working space, and the user replies “Approved.”](./assets/examples/installation-approval.png)

### 5. Handoff

The installer selected **Splash**. Qwen4 generated **79.6 tokens/s at 16,379 input tokens** and **83–86 tokens/s at 93,692 input tokens**. Both Sokoban levels passed browser testing. [Open the handoff screenshot](./assets/examples/handoff.png).

![The handoff shows the model selector, tested context, measured speeds, and Sokoban result.](./assets/examples/handoff.png)

### 6. Select the local model in OpenCode

Open your project, open the model picker, and search for the name in your handoff. This run registered **Qwen4 35B (Local)** in the catalog shared by Desktop and Terminal. The screenshot shows the **terminal** `/models` picker. [Open the picker screenshot](./assets/examples/model-picker.png).

![OpenCode’s terminal model picker filtered to Qwen4 35B (Local), listed under the Local Qwen4 provider.](./assets/examples/model-picker.png)

## Roadmap

- **Windows support:** Extend hardware detection, installation, tuning, and verification to Windows machines.
- **Community-maintained model and hardware directory:** Build a searchable wiki of tested model and hardware combinations, with settings, measured speeds, usable context, and coding results people can compare.
- **Local trials of multiple models:** Extend the research phase so the installer can try several candidates on the user’s machine, run the same coding tasks on each, and select the best performer using local results rather than relying on published benchmarks alone.

## License

The installer skill is available under the [MIT License](LICENSE). Downloaded models and runtimes retain their own licenses.

## Acknowledgements

[Dmitry Ryabkov’s `local-ai-mac` guide](https://github.com/dmitryryabkov/local-ai-mac) was the inspiration and starting point for this skill.
