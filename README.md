# Local AI coding installer — v36

A macOS-only, **model-agnostic, hardware-agnostic (within Macs), and coding-harness-agnostic** agent skill. This is a structural refactor of `LOCAL_AI_MAC_AGENT_v35.md`, not a new model benchmark or a guarantee of success.

## Files

```text
local-ai-coding-installer-v36/
├── SKILL.md                        # Small entry point: execution, phases, stopping rules
├── README.md                       # Human instructions
├── CHANGELOG.md                    # v35 → v36 mapping and behavioral changes
├── references/
│   ├── operations.md              # Permissions, UX, active-time accounting
│   ├── discovery.md               # Model discovery, artifacts, accelerators, approval
│   ├── installation.md            # Safe runtime and harness integration
│   ├── optimization.md            # Context, speed, drafting, compaction, safety
│   ├── acceptance.md              # Exact Sokoban levels and independent browser tests
│   └── handoff.md                 # Human overview, technical appendix, rollback
└── templates/
    ├── RUN_STATE.md               # Persist current phase and next tool action
    ├── APPROVAL_PLAN.md           # Concrete scope before download/install
    ├── DECISION_RECORD.md         # Material evidence-based decisions
    ├── OPTIMIZATION_MATRIX.md     # Applicable experiments and outcomes
    ├── INSTALLATION_ISSUES.md     # Append-only issues
    └── HANDOFF_REPORT.md          # One-screen human summary + evidence sections
```

## How to run

1. Copy or unzip the **whole folder**, keeping relative paths intact, into a place your coding agent can read. A supported agent skill directory is ideal; otherwise point the agent directly to `SKILL.md`.
2. In your coding agent, ask: **“Read and follow `@local-ai-coding-installer-v36/SKILL.md`. Execute its authorized steps; do not stop at an intermediate status update. Ask for approval only when you have a concrete installation plan.”** Adapt the `@...` reference to the syntax of your tool.
3. Review the single recommendation/approval plan. Only approve the downloads and configuration changes you want.
4. After approval, the agent should proceed through integration, optimization, independent Sokoban verification, and handoff without unnecessary questions.

For **a preselected model**, say so in the same prompt. The agent skips broad comparison but still audits its selected weights, possible acceleration, runtime compatibility, safety and approval scope.

Do **not** hand over just `SKILL.md`; it deliberately links to required references. A file attachment service that flattens the directory may not preserve relative references.

## How to evaluate v36 versus v35

- Did the agent reach a concrete approval request in the first uninterrupted phase, instead of ending on “research in progress”?
- Did it load each reference only when needed, and recover correctly from context compaction?
- Did it discover credible model-specific accelerators outside a chosen conversion repository, compare feasible runtime builds, and justify unresolved paths?
- Did it integrate with the **detected** coding harness, rather than assuming one?
- Did it stay within the approved active-time budget, test real automatic compaction, and independently verify Sokoban?
- Were the number of questions and the technical complexity of the final handoff acceptable for a nontechnical user?

**Note:** All detailed rules from v35 are preserved in phase references, with cross-references rewritten to local paths. `SKILL.md` intentionally does not repeat those requirements. A longer *total* skill can be appropriate when only a small, relevant subset is loaded at each phase.
