# Gate, Verification & Multi-Seed Ops Recipes (`research-agent-protocol`)

## 1. Automated Scope-and-Test Gate Contract

Implement or reuse a lightweight gate script (`scripts/gate_check.py`) that enforces:

1. **Diff scope:** Collect all differences against `--base <MAIN_BRANCH>` (staged, unstaged, committed on branch, AND untracked non-ignored files, checking **both** sides of renames).
2. **Allowlist syntax:** Repeatable `--allow`. Directories **must** end with `/` (exact prefix match); files match exactly. Anything else -> `[GATE FAIL]`.
3. **Hard-forbidden paths:** Reference datasets, third-party vendored trees, checkpoints, weights, logs, build dirs, compiled `*.so`, TB events, and caches fail **even if listed in `--allow`**.
4. **Real test execution:** Run `pytest -q <targets>` (or full suite if omitted). Require `rc == 0`, `executed > 0`, and `passed >= 1` (all-skip = FAIL). Print:
   - `[GATE PASS] changed=N base=<MAIN_BRANCH>`
   - `TESTS (pytest): rc=0 executed=E passed=P skipped=S failed=F`
5. **Docs-only bypass:** `--skip-tests` is rejected if any code, config, or script file changed.
6. **Hard failures:** Git errors, empty/broken discovery, or invalid CLI flags exit non-zero.

## 2. Minimum Verification Matrix by Task Type

| Task Type | Minimum Required Checks | Required Evidence |
|---|---|---|
| **Docs / Task Card** | `git diff --check`; gate with `--skip-tests`; check no temp worktree paths | `[GATE PASS]`, clean diff review |
| **Algorithm / Feature** | `py_compile`; base smoke; focused pytest + edge/boundary tests; tiny CPU `--fast` end-to-end smoke | exit codes, pytest counts, config JSON excerpt confirming overrides & default parity |
| **Bug Fix / Refactor** | Repro failing case (or regression test); fix; base smoke; affected tests + new deterministic regression test | before/after evidence, `executed/passed/skipped/failed`, no weakened tests |
| **Compiled / Native Extension** | Build in unique ignored build dir; check active flag & `ldd`; self-test + parity test | build OK line, `.so` paths, exact tolerance/bit-exact result |
| **Zero-Training Eval / Probe** | 1-seed smoke first; check initial-state fingerprint parity across methods; full batch | exit codes, wall time, fingerprint match boolean, ban/mode assertions |
| **Formal Long Training** | Base smoke passed; user confirmed compute; session-independent launcher; verify initial steps & logs | exact CLI, unit/PID, log path, run dir, checkpoint status, `smoke` vs `formal` label |

## 3. Paired Multi-Seed Statistical Recipe

1. **Primary unit:** paired difference `d_s = score_baseline(s) - score_comparator(s)` over identical seeds `s`.
2. **Descriptive stats per arm:** `n`, `mean`, `median`, `SD`, `IQM` (interquartile mean, trimmed 25% each tail), tier breakdown, realized budget metric (e.g., `query_rate`), catastrophic failure count (`<0.25`), and near-ceiling counts (`>=0.75`, `>=0.90`).
3. **Inference:**
   - **Exact paired sign-flip test** (enumerate all `2^n` signs for `n <= 14`) -> exact two-sided `p`.
   - **Bootstrap 95% CI** (stratified/paired resampling over seeds) or Student-t 95% CI (report small-`n` power floor honestly; note `n=3` cannot reach `p<0.05` two-sided!).
   - **Multiple comparisons:** Apply **Holm-Bonferroni** across the pre-registered primary family (e.g., `m=3`).
   - **Pooled episode metrics (held-out banks):** Report Wilson 95% CI alongside seed-level summary (never use Wilson CI alone to claim cross-seed superiority).
4. **Aborted runs:** Preserve late failure dirs untouched. Report **available-case** paired stats (primary) + **ITT=0** sensitivity (when informative) + exact abort count/step/error line per arm.

## 4. Session-Independent GPU Queue Supervision Recipe

1. **Empirical concurrency tuning:** Measure aggregate throughput (`steps/min` or `jobs/h`) at `c=4, 6, 8` before committing a long run. Tiny-kernel Python/RL workloads often saturate scheduling at `c=6` and *regress* at `c=8` even when VRAM looks free.
2. **Queue runner (`systemd-run --user` or `tmux`):**
   - Detached from agent/chat restarts.
   - Poll interval ~60s; check `gpu_free_mib >= min_free_mib` before launching each slot.
   - Auto-retry (`max_retries=1`) **only** early non-deterministic startup aborts (`step < ~2%` of horizon) into a fresh `*_retry` output dir; preserve late aborts untouched for audit.
   - Write a deterministic completion flag (e.g., `BATCH_COMPLETE.flag`) only when `running == 0 and pending == 0`.
3. **Low-noise periodic monitoring (e.g., 30-min cron):**
   - Check supervisor `is-active`, completion flag, heartbeat counts, `nvidia-smi` util/VRAM/power, and any newly completed arm or new failure.
   - Keep healthy routine checks to **2–4 lines**.
   - When an arm hits full `n`: compute paired stats vs primary baseline, update task card `Handoff`, and post a concise milestone table.
   - Immediately inspect traceback of any new terminal failure.
   - When sharing GPU with a zero-training eval worker, reserve headroom (e.g., drop training `c` by 1) and verify VRAM margin.

## 5. Escalation & Fallback Quick Reference

| Situation | Decision |
|---|---|
| Task splits into 2–4 disjoint dirs/evals | Parallelize with `/orchestration` (or equivalent multi-agent runner) in one batch |
| Shared registry / tight sequential chain | Keep serial (one card at a time) |
| Model slug/API rejected or auth fails | Do **not** retry silently; switch to verified fallback or report exact error |
| Same error after 2 builder fix rounds | `STOP: RETRY_LIMIT` -> re-check premise/spec first, then escalate model tier |
| Weakened test / fabricated output / scope leak | `REPLACE_MODEL` immediately with >= 2 evidences; audit/revert suspect diff |
| High-stakes public review / paper claim | Sanitize to isolated bundle -> parallel blind review by 2–3 distinct strong models |
| Chat server restarts during long run | Verify detached supervisor survived, re-arm periodic cron, check live worker liveness before respawning |
