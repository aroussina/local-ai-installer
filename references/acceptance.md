# Phase 4: independent Sokoban acceptance

Read only once the final coding profile is deployed and the optimization completion challenge is recorded. Keep the evaluator solutions below **out of the local model's context**. The local model writes and repairs all game code; the installer observes, plays, tests and reports defects, but never substitutes its own implementation.

**Exit condition:** Independently verified, visibly playable two-level Sokoban, including launch for the user within both active-time budgets; OR a clearly reported FAIL/BLOCKED/UNVERIFIED outcome with an explicit request for a **specific** amount of extra time when the approved cap is reached. Never mark failure as PASS because source tests or a win flag succeeded. Then read Phase 5 to hand off.

---

Run the selected local model **through the actual harness** in a fresh empty project, with a self-contained playable browser Sokoban game (`index.html`, no dependencies). Require arrow-key movement, walls, legal one-crate pushing, goals, undo, restart, two fixed levels, completion and level progression. Game generation is **validation**, not the installation's objective; do not polish or extend it.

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

**Playability is a mandatory acceptance gate.** First open the actual game in the user's browser at normal zoom and verify that the board is comfortably visible, cells are distinguishable, and the player, crates, walls and goals are visible in every relevant state, including on ordinary floor cells. Verify visible instructions and usable controls. A collapsed board, invisible actors, broken input, or a runtime error affecting required behavior is a **FAIL**, even if internal state or a completion message says the level was won.

Then independently interact with the real game: wall/crate collisions, legal pushes, undo, restart, both levels solved through normal keyboard input, and visible completion and progression. Check final-level controls as well as startup. Observe the rendered board as moves happen. Evaluator solutions may guide keyboard input, but **blindly replaying solutions into an unreadable game, inspecting hidden state, or reaching a win flag is not proof of playability**. Syntax checks, screenshots, DOM assertions and model-written tests are supporting evidence, not substitutes for visible gameplay.

**Repair until playable or the budget is exhausted.** When a required check fails, give the local model a targeted report of observed symptoms, errors and expected behavior; let it repair the game, reload the actual artifact, and independently retest the failure and affected gameplay. Repeat as needed within the remaining time. There is **no fixed one-repair limit**. Do not stop merely because one repair was attempted, the model claims success, a test reports PASS, or the installation/tool checks passed. Do not polish or extend the game while required behavior is still broken. Clean retries for integration/configuration corrections also consume the same budget.

**Time and status:** All generation, diagnosis, repair, retries, browser verification and playable-game launch must fit within the same **30-minute Sokoban cap** and remaining overall evaluation budget, unless the user explicitly approves extra time. Neither retries nor repairs reset either clock. Record the time at which the full playability gate passes, not merely when code is written or a win message appears. Report functionality and time separately:
- **Functionality PASS** only when the complete visible-playability and interaction checks pass; **FAIL** for known required-behavior defects; **UNVERIFIED** when independent verification is unavailable; **BLOCKED** for missing access/approval.
- **Time PASS** only when that complete functionality PASS is independently established and the playable game is launched for the user within both applicable budgets. A functionality FAIL cannot receive a time PASS. **Time FAIL** if the applicable budget expires before this; **UNVERIFIED** if timing or verification is unavailable; **BLOCKED** for missing access/approval.
- If approved extra time later enables success, report the later functionality result and additional duration separately; do not retroactively mark the original-budget time result PASS.

**At the budget limit:** Apply `references/operations.md`'s stop-and-ask rule: stop evaluation work, including generation, repair, testing, browser verification and launch attempts, and checkpoint the results even if the game is incomplete. State plainly **“The game is not playable”** when that is the observed result; if playability is only unverified, say so instead. In chat, briefly explain what is still wrong or unchecked and give a realistic estimate to finish the repairs, verification and launch. **Explicitly ask whether the user approves that specific amount of extra time or wants to stop with the current report.** Cover both the Sokoban cap and overall ceiling in one request if both need more time. Keep the detailed defects, failed/unrun checks, elapsed time, repair attempts and measured causes of delay in the report; distinguish them from hypotheses. Do not silently finish a last check past either limit, treat “nearly finished” as permission, or present a broken artifact as accepted.

**Boundary:** Sokoban is the only user-facing application acceptance test in this installation. The scoped tool operations and disposable coding fixtures required by `references/installation.md` and `references/optimization.md` are permitted; they are installation diagnostics, not additional application projects. For later ordinary development, **user acceptance controls whether the application result is satisfactory**, even when defects remain. Analyze subsequent project logs for installation-relevant latency, tool reliability, output truncation, compaction and memory without turning them into extra coding benchmarks. Sources:
- per-turn timings, token counts, finish reasons and tool calls: the harness session export;
- prefill/decode speed and draft acceptance: the runtime log's per-request timing lines;
- memory: the server's peak footprint plus the swap trend.

Start a memory monitor before the session if live free-memory figures are wanted.
