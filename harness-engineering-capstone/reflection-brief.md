# Reflection Brief — Harness Engineering Capstone

**Environment**

- Model(s): `claude-haiku-5-5` for System 1 (live, per `system1/run_20261214_181336/summary.md`) and System 2 (live, default model; `case_facts_call.json` shows `"model": "claude-haiku-5-5"`). System 3 uses no model (validator is offline). System 4's shift ran offline from `fixtures/recorded_responses/shift_C_2026-04-30.json`, so no live model call was made for it.
- OS / Python: Linux (gVisor kernel 4.19.0), Python 3.13.18 (installed with `uv python install 3.13`) in a separate `.venv` per system.
- Approx. API spend: System 1 reports $0.0198 total (`summary.md`). System 2 does not report dollars; its token totals are in `budget.json` and `case_facts_call.json`. Total is well under the README's $1–5 estimate.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** The `stop_reason` sequence for `claim_01_kitchen_fire` (`system1/run_20261214_181336/traces/claim_01_kitchen_fire.jsonl`) is `tool_use → tool_use → tool_use → end_turn` across 4 turns, with input tokens rising 3,458 → 4,260 → 4,664 → 5,614. The decision lives in `claims_intake/loop.py`, function `run()`: a `while True:` loop that returns a `FinalState` when `response.stop_reason == "end_turn"` (line 103), dispatches tools and continues when it equals `"tool_use"` (line 113), and raises `UnexpectedStopReason` on anything else (line 130). There is no turn cap; the `Budget` object is the only safety net, as the docstring states.

2. **Anti-pattern.** `tests/test_antipatterns.py` (line 51) fails if `loop.py` uses an integer-literal iteration cap as the stopping mechanism. If the loop were `while turn < 3`, the claims that needed more turns would stop before `end_turn`: in my run `claim_03_water_damage` took 5 turns and `claim_08_minor_porch_damage` took 5 turns (`summary.md`), so they would be cut off mid-claim with no routing decision. The test passed in my run (`system1/pytest.log`: 30 passed).

3. **Tool design.** `classify_claim` takes a 0.0–1.0 confidence and a one-sentence rationale. `escalate_to_human` takes a `reason` enum (`low_confidence | missing_facts | …`). Both reason about uncertainty, and `request_clarification` also lists candidate claim types, so the descriptions have to separate them: `route_to_adjuster` is for confident routing, and `escalate_to_human` is for the case the agent cannot resolve. In `claim_06_low_confidence_escalation`, the agent chose `escalate_to_human` with `reason: missing_facts` and confidence 0.4, not a route. Per the `loop.py` docstring, tool errors come back as serialized JSON with `is_error=true` and are never raised, so the model can read the error and pick another tool instead of crashing the loop. I did not trigger an error case myself, so that part is from reading the code, not from my run.

4. **Your numbers.** `claim_03_water_damage` took 5 turns, 1 clarification (`clarifications_asked = 1`), 24,485 input and 2,009 output tokens, est. $0.0035, and routed. `claim_01_kitchen_fire` took 4 turns, 0 clarifications, $0.0026. All 8 outcomes matched fixture expectations (7 routed, `claim_06` escalated). The README gives no per-claim sample numbers, so I can't compare against a sample. The difference between the two claims is the extra clarification turn on `claim_03`.

### System 2 — Context strategy

5. **The reduction.** `system2/run_20261214-181458/budget.json`: baseline 52,347 tokens, assembled 22,841, reduction 56.37% (the requirement is ≥50%). The active segment dominates at 21,374 tokens, 93.6% of the assembled context; `case_facts` is 270, `resolved_refund` 593, `resolved_subscription` 625. The active turns stay verbatim because they are the customer's most recent, unresolved messages, and the model has to answer from their exact wording. The baseline is 52,347 rather than the README's "~47k", because `budget.json` counts with the `count_tokens` endpoint.

6. **Summarize vs preserve.** Resolved segments are compressed: the refund segment goes from 16,357 compression-input tokens down to 593 assembled tokens, and the subscription segment from 15,836 down to 625. The active segment is preserved byte-exact, which is enforced by `test_active_segment_byte_exact` (PASSED in `system2/pytest.log`). The case-facts block is kept as fixed-order markdown at 270 tokens, since it holds the identifiers and statuses the eval questions depend on. The rule is: summarize resolved history, keep the live tail and the identifiers byte-exact.

7. **Facts block.** In `eval.jsonl` (with the case-facts block) 5 of 6 questions pass. In `eval_control.jsonl` (facts stripped), Q1 still passes but Q6 regresses: it answers "Unknown… the case record… does not include a structured status token", while the main run returns `payment_update_status: in_progress`. The regression is the proof: the summary paraphrased away the exact status token, and only the facts block carries it verbatim. The control threshold was ≥1 regression, and 1 of 2 regressed.

### System 3 — Claude Code config

8. **Path-scoped rules.** `.claude/rules/tests.md` has `paths: ["**/*.test.tsx", "**/*.test.ts"]`. `react.md` uses `src/components/**/*` and `src/pages/**/*`, and `api.md` uses `src/api/**/*`. A test file can sit anywhere in the repo, so a directory-level CLAUDE.md would need a copy in every folder that holds tests. A single glob reaches all of them. `test_ac_02_06` confirms a test file matches the tests rule and the React rule.

9. **Forked skill.** `.claude/skills/deploy-check/SKILL.md` declares `context: fork` and an `allowed-tools` list of `Read`, `Grep`, `Glob`, and read-only git and `gh` commands (`git status`, `git diff`, `git log`, `gh pr view`, `gh pr checks`). Forking keeps the enumeration and diff output out of the main session, and the caller receives one pass/fail summary. Read-only means a bad run cannot modify files or push. Without the fork, the verbose traces fill the main context; without the read-only list, a checking step could write to the branch. `test_ac_04_02` and `test_ac_04_03_allowed_tools_read_only` both passed.

10. **Scope.** The validator checks that `CLAUDE.md` documents the scope split, using the regexes in `ecommerce_team_config/claude_md.py` (lines 9–10), and returns `OK` (`system3/validator.log`). Project-level in this config: `./CLAUDE.md`, `.claude/rules/`, and `.claude/standards/`, which live in git and are shared. User-level: `~/.claude/commands/` and `~/.claude/skills/`, for personal items such as the `/morning` summary command that `CLAUDE.md` itself uses as its example. The validator matches text in the doc, so it confirms the scope is documented, not that the files exist at either level.

### System 4 — Orchestration

11. **Push work down.** The warm tier holds 40 rows (`WarmStore` count in `data/warm.sqlite`). The shift C run pulled 17 new defects with `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?` (`shift_monitor/warm.py`, `defects_since`), which uses index `idx_defects_ts` (line 20). The `run_shift` output reads `shift C: 17 new defects` (`system4/run_shift_output.log`). The model never sees the other 23 rows, because the SQL filter runs before any prompt is built. `test_gather_new_defects_has_no_python_side_filtering` and `test_build_rich_prompt_stays_under_4000_chars` both passed.

12. **Crash recovery.** `shift_monitor/recovery.py`, `decide()`: no steps → fresh; manifest complete → fresh; last step within `STALE_RESUME_THRESHOLD_MINUTES = 30` → resume; otherwise fresh. The 30-minute threshold is about 1/16 of an 8-hour shift. A fresh start with an injected summary is sometimes more reliable: resuming mid-step replays state that may be more than 30 minutes stale, while the injected summary is a compact, bounded snapshot (`current_shift_summary` and `active_alerts` in `hot_state.json`). I did not kill a run mid-shift myself; the boundary is covered by `test_recovery_decide_truth_table`, which passed at the 30/31-minute edge (`system4/pytest.log`). For forked investigations (`shift_monitor/fork.py`), `fork_for_hypothesis()` copies the baseline `hot_state.json` into an isolated per-hypothesis directory (`forks/<hypothesis_id>/hot_state.json`) via `shutil.copyfile`, so the main state file is never mutated. Each fork writes to its own `forks/<hypothesis_id>/scratchpad.jsonl` without cross-contaminating sibling forks or the main shift state, and `merge_findings()` appends fork conclusions into the main `shift_scratchpad.jsonl` without rewriting pre-existing lines. This isolation is verified in `system4/pytest.log` by `test_fork_for_hypothesis_copies_state_without_mutating_base`, `test_two_forks_produce_independent_scratchpads`, and `test_merge_findings_appends_without_rewriting_existing` (all PASSED).

13. **Small state.** `system4/hot_state.json` is 965 bytes, well under the ~5 KB budget. It has 17 `recent_defect_hashes`, and `test_hotstate_rejects_more_than_20_hashes` enforces the cap of 20. The budget matters because this runs once per shift indefinitely: if state grew with history, each session would start larger than the last, and the cap keeps the cost flat. The shift also appended one line to `system4/shift_scratchpad.jsonl`.

---

## Part 2 — Synthesis

14. **Three layers.**
    - Model: the Claude call. In System 1, `claims_intake/client.py` configures the client (`claude-haiku-5-5`) invoked per-turn by `claims_intake/loop.py` (3–5 turns per claim in `system1/run_20261214_181336/summary.md`); in System 4, `shift_monitor/client.py` wraps a single call per shift (`system4/run_shift_output.log`).
    - Harness: System 1's `claims_intake/loop.py` (stop-reason dispatch) with `tools.py` and the `Budget`. System 3's `.claude/` tree (`CLAUDE.md`, path-scoped rules, `/review` command, and `deploy-check` skill, validated `OK` in `system3/validator.log`) shapes the Claude Code session that drives the work.
    - Orchestration: System 4's `shift_monitor/pipeline.py` `run_shift`, which filters via SQL (`shift C: 17 new defects` in `system4/run_shift_output.log`), calls the client once, writes `system4/hot_state.json` (965 bytes), and appends to `system4/shift_scratchpad.jsonl`. `shift_monitor/recovery.py` decides resume vs fresh, and `shift_monitor/fork.py` isolates hypothesis forks.

15. **Deterministic vs prompt.** Deterministic in code: System 4's `hot_state` rejects more than 20 hashes and writes atomically (`test_hotstate_rejects_more_than_20_hashes` and `test_hotstate_atomic_write` PASSED in `system4/pytest.log`). System 1's loop terminates only on `end_turn` or raises (e.g., turn 4 of `system1/run_20261214_181336/traces/claim_01_kitchen_fire.jsonl`). System 3's `deploy-check` is read-only by its `allowed-tools` list (`test_ac_04_03_allowed_tools_read_only` PASSED in `system3/pytest.log`). Prompt-guided: System 1's `classify_claim` and escalation judgment (choosing `escalate_to_human` with confidence 0.4 on `claim_06_low_confidence_escalation`), and System 3's `/review` checklist asking for judgment about a diff. Use code wherever the rule must hold every time (budgets, termination, read-only access, atomic writes). Use the prompt where the answer depends on reading the content, such as classifying a claim or deciding whether the facts are sufficient.

16. **Context, two faces.** Within one conversation (System 2), 52,347 tokens became 22,841 (56.37%) by summarizing resolved segments and keeping the live tail verbatim. Across sessions (System 4), the state carried between shifts is 965 bytes: a summary, 17 hashes, and three alerts, while the other rows stay in the warm tier and come back only through a SQL query. The principle is the same: keep what the next decision needs and drop the rest. The mechanism differs. System 2 uses model summarization within a fixed budget, and System 4 uses explicit schema caps and indexed queries across sessions.

17. **Reliability you can't see in one run.** `test_hotstate_atomic_write` (PASSED in `system4/pytest.log`) checks that a write interrupted partway does not leave a corrupt `hot_state.json`. A successful run always writes the file cleanly (like my 965-byte `system4/hot_state.json`), so one good run would not show this. It matters before shipping because a shift that crashes during the write would otherwise leave the next shift with unreadable state. I did not induce a crash myself, so this is from the test, not from my run.

18. **Blast radius.** Pick System 1. Its tools (`lookup_policy`, `record_claim_fact`, `classify_claim`, `assess_severity`, `request_clarification`, `route_to_adjuster`, `escalate_to_human`) write to local files: routed claims go to `queues/*.jsonl` and escalations to `escalations.jsonl`. In my run, 8 claims wrote to 4 queue files plus the escalations file. If the agent misbehaves, the blast radius is the claims in that run: a wrong route puts a claim in the wrong adjuster queue, and an unnecessary escalation adds work. The kill switch is the `Budget` (token and wall-clock limits from config), which halts the loop; the queue files can be cleaned up afterward because they are plain JSONL.

---

## Part 3 — Honest assessment

19. **What broke.**
    - Python 3.13 was not on the machine (only 3.8 and 3.10). I installed it with `uv python install 3.13` (about 2 minutes).
    - System 2's first `pytest` run showed 28 passed and 2 skipped, not 30. The two skips need run artifacts. The skip message says to run `--build`, but `--all` produced the artifacts too. After running `python -m retail_context.run --all`, the suite showed 30 passed (`system2/pytest.log`).
    - System 4's seed command in the README failed because `data/` did not exist, so I created it first.
    - System 1's README says 29 tests; the suite has 30, which matches the project instructions.

20. **What you'd change.** System 2's main eval answer for Q5 ("Did the customer receive their subscription proration refund?") came back as "Not yet confirm" with 256 output tokens. The `expected_fragment` was "prorated", and the transcript does contain the prorated-refund text. The eval caps output at `max_tokens=256` (`retail_context/evaluate.py`, line 69), so the answer may have been cut off or mis-extracted. I have not confirmed the cause. Before trusting the 5/6 result, I would log the full response and check whether the cap or the extraction is the problem. I would also add a crash test for System 4's shift write, since the atomic-write test covers the code path but I have not run it against a real interruption.
