# Phase 4: independent Sokoban acceptance

Read once a safe usable final profile is deployed and the core completion review/partial-continuation decision is recorded. If no such profile exists, skip generation and hand off its blocker. Keep evaluator solutions out of the local model's context. The local model writes/repairs all game code; the installer observes, tests and reports defects, never substitutes an implementation.

**Exit condition:** Independently verify and launch the visibly playable two-level Sokoban game within both active-time budgets, or record the observed failure or blocker. If a budget is exhausted and further work remains, use the time decision below. Then read [Handoff](handoff.md).

---

Run the selected local model **through one verified, approved harness** in a fresh empty project. If several qualify, use the user’s preferred target when specified and record which one runs the game. Ask the local model to build a self-contained playable browser Sokoban game (`index.html`, no dependencies). Require arrow-key movement, walls, legal one-crate pushing, goals, undo, restart, two fixed levels, completion and level progression. Game generation is **validation**, not the installation's objective; do not polish or extend it.

**Clock ownership:** Record the Sokoban start before the first game-specific preparation or generation action. Its clock covers prompt/fixture preparation, generation, repairs, server startup, browser verification and final user-facing launch. Use the active-time accounting in [Operations](operations.md). Keep this clock across sessions and handoff.

**Level 1**
```text
########
#      #
#  . . #
#  $ $ #
#   @  #
#      #
########
```

**Level 2**
```text
##########
#        #
# .  # . #
#    #   #
# $    $ #
#    $   #
#   @  . #
#        #
##########
```

`#` wall; `@` player; `$` crate; `.` goal; space floor. **Evaluator-only solutions:** level 1 `LUDRRU`; level 2 `ULLUUDRRRDLDRRURUU`. Never supply solutions or game code to the local model. The installer may inspect, test and send targeted error reports, but **all game implementation and repairs must be performed by the selected local model through the actual harness**. The installer may not write or repair the game's code.

**Playability is a mandatory acceptance gate.** Start an owned local server for the generated artifact and verify the exact user-facing URL in the browser; this served version is the acceptance target. At normal zoom, check a comfortably visible board, distinguishable cells/actors, visible instructions and usable controls. A collapsed board, invisible actor, broken input or runtime error is FAIL even if hidden state or a completion message claims success. Missing browser access is BLOCKED. If verification was not performed for another reason, record UNVERIFIED and explain why. Source-only tests do not replace play.

Then independently interact with the real game: wall/crate collisions, legal pushes, undo, restart, both levels solved through normal keyboard input, and visible completion and progression. Check final-level controls as well as startup. Observe the rendered board as moves happen. Evaluator solutions may guide keyboard input, but **blindly replaying solutions into an unreadable game, inspecting hidden state, or reaching a win flag is not proof of playability**. Syntax checks, screenshots, DOM assertions and model-written tests are supporting evidence, not substitutes for visible gameplay.

**Complete launch here, not in Phase 5.** After all checks pass, reset the served game to the beginning, verify that starting state, and leave the owned server running. Record exact URL, artifact identity, server/process ownership, verified stop command and the completion timestamp. Only then may the original-budget functionality/time verdict be finalized. Handoff reuses this launch rather than starting a second one.

Before handoff, include any reply-limit stops from game generation or repairs in the sizing verdict. A playable game after a retry is a game pass, not an uninterrupted write. If this changes the evidence for a sub-25% profile, revisit the [final reply-share checkpoint](optimization.md#final-reply-share-checkpoint) within the existing clocks or report the comparison as unresolved.

**Repair until playable or the budget is exhausted.** When a required check fails, give the local model a targeted report of observed symptoms, errors and expected behavior; let it repair the game, reload the actual artifact, and independently retest the failure and affected gameplay. Repeat as needed within the remaining time. There is **no fixed one-repair limit**. Do not stop merely because one repair was attempted, the model claims success, a test reports PASS, or the installation/tool checks passed. Do not polish or extend the game while required behavior is still broken. Clean retries for integration/configuration corrections also consume the same budget.

**Time and status:** All generation, diagnosis, repair, retries, browser verification and playable-game launch must fit within the same **30-minute Sokoban cap** and remaining overall evaluation budget, unless the user explicitly approves extra time. Neither retries nor repairs reset either clock. Record the time at which the full playability gate passes, not merely when code is written or a win message appears. Report functionality and time separately:
- **Functionality PASS** only when the complete visible-playability and interaction checks pass; **FAIL** for known required-behavior defects; **UNVERIFIED** when independent verification is unavailable; **BLOCKED** for missing access/approval.
- **Time PASS** only when that complete functionality PASS is independently established and the playable game is launched for the user within both applicable budgets. A functionality FAIL cannot receive a time PASS. **Time FAIL** if the applicable budget expires before this; **UNVERIFIED** if timing or verification is unavailable; **BLOCKED** for missing access/approval.
- If approved extra time later enables success, report the later functionality result and additional duration separately; do not retroactively mark the original-budget time result PASS.
- Any game repair, browser revalidation or relaunch needed during handoff resumes this same clock and also counts toward overall active time. Check both allowances before acting. Pure report writing uses the reporting allowance; changing phase names does not move game work outside its cap.

**At the budget limit:** Apply `references/operations.md`'s stop-and-ask rule: stop evaluation work, including generation, repair, testing, browser verification and launch attempts, and checkpoint the results even if the game is incomplete. State plainly **“The game is not playable”** when that is the observed result; if playability is only unverified, say so instead. In chat, briefly explain what is still wrong or unchecked and give a realistic estimate to finish the repairs, verification and launch. **Explicitly ask whether the user approves that specific amount of extra time or wants to stop with the current report.** Cover both the Sokoban cap and overall ceiling in one request if both need more time. Keep the detailed defects, failed/unrun checks, elapsed time, repair attempts and measured causes of delay in the report; distinguish them from hypotheses. Do not silently finish a last check past either limit, treat “nearly finished” as permission, or present a broken artifact as accepted.

**Boundary:** Sokoban is the only user-facing application acceptance test in this installation. The scoped tool operations and disposable coding fixtures required by `references/installation.md` and `references/optimization.md` are permitted; they are installation diagnostics, not additional application projects. For later ordinary development, **user acceptance controls whether the application result is satisfactory**, even when defects remain. Analyze subsequent project logs for installation-relevant latency, tool reliability, output truncation, compaction and memory without turning them into extra coding benchmarks. Sources:
- per-turn timings, token counts, finish reasons and tool calls: the harness session export;
- prefill/decode speed and draft acceptance: the runtime log's per-request timing lines;
- memory: the server's peak footprint plus the swap trend.

Start a memory monitor before the session if live free-memory figures are wanted.
