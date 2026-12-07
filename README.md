# Local AI Installer

Local AI Installer is a **Mac-only** skill that helps you run a coding model locally in the coding agent you already use.

The skill installs and tunes **one model per run**. It checks your Mac’s memory and disk space, asks for approval before downloading the model, then tests settings against real coding tasks. It can compare settings for that model, but it does not install and benchmark multiple models to find the best one for your hardware.

The skill is intended for system-wide installation. That part is still in development. This repository contains the [skill definition](SKILL.md), its [phase guides](references/), and the [blank templates](templates/) used to record installation and test results.

## Acknowledgments

[Dmitry Ryabkov’s `local-ai-mac` guide](https://github.com/dmitryryabkov/local-ai-mac) was the inspiration and starting point for this skill.
