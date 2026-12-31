# Engineering & Scientific Anti-Pitfall Checklist (Cross-Project)

Distilled from white-box infrastructure, simulation, statistical, and RL algorithm audits across multiple repositories. Check before committing code or claiming results.

## 1. Boundary & Scope Discipline
- [ ] Only files inside `Writable Scope` changed; shared registries/core configs untouched unless explicitly authorized.
- [ ] External/third-party source and reference data directories are untouched.
- [ ] No unverified CLI flag guessing (especially legacy `type=bool` flags where `"False"` evaluates truthy). Always inspect `--help` and parsed config JSON.
- [ ] No hot-editing source files used by active training/eval processes.

## 2. Numerical Stability, Masks & Fail-Closed Semantics
- [ ] Positivity guards use `math.isfinite(x) and x > 0.0` (never naive `x <= 0.0`, which lets `NaN` pass).
- [ ] Boolean/permission/liveness/validity masks inspect raw dtype first and accept **only** `bool` or finite `{0, 1}`—reject `NaN`, `Inf`, and other values. Never rely on implicit `.bool()` or `>= 0.5`.
- [ ] Safety interlocks default to fail-closed (no action / no launch / no overwrite).
- [ ] Relative thresholds and denominator floors stay on the same scale/units.
- [ ] Guard `exp`, ratios, norms, and cumulative sums against `float32`/`float64` overflow/underflow.
- [ ] Assert finite losses and gradients before `optimizer.step()`. Exported JSON uses `allow_nan=False` (or explicit finiteness checks).

## 3. Cross-Layer & Batching Integrity
- [ ] Downstream layers validate their own invariants independently instead of assuming upstream filtering.
- [ ] Deduplicate simultaneous terminal/reward-credit events (e.g., multi-agent collisions/hits on one target) while preserving per-event audit logs.
- [ ] Bootstrap/terminal masking handles both `terminated` and truncated slots with pre-reset terminal observations/masks.
- [ ] Test every batched operator on **both `B = 1` and `B > 1`** (watch out for singleton broadcast dims in `scatter`/`gather` and 1D scalar fills).
- [ ] Deep-copy nested mutable payloads (`extra` dicts, auxiliary action fields) across step/snapshot/restore boundaries.
- [ ] Reversible snapshot/restore saves and restores Python, NumPy, and PyTorch CPU/CUDA global RNG state symmetrically.

## 4. Transactional State, Checkpoints & Execution Identity
- [ ] Follow **"validate all inputs -> construct candidate state locally -> commit atomically"** in `restore()`, `load_checkpoint()`, and file writers (write temp + atomic rename).
- [ ] Never destroy an existing valid handle/weight/optimizer state before new state validates cleanly.
- [ ] Never swallow cleanup/restore exceptions in `finally` when a primary exception is active—chain both errors.
- [ ] Bind caches, eval suites, and exports to **complete execution identity**: scenario, seed(s), sample count, deterministic flag, device, backend, key hyperparameters, code/checkpoint hash (recomputed dynamically, not cached once).
- [ ] Use cross-process locking + atomic write for shared read-merge-write caches; use exclusive creation (`mode="x"`) or unique suffixes for auto-named exports so parallel writers never clobber each other.
- [ ] Verify resume semantics explicitly (step count, optimizer, scheduler, EMA, RNG, replay buffer). Do **not** assume partial checkpoints produce exact continuation—run a short warmup/resume probe first.

## 5. Statistical & Benchmark Honesty
- [ ] Independent training seed is the statistical unit for cross-seed inference; keep pairing intact across seeds (`B1_sX` vs `arm_sX`). Never pool episode-level tests across seeds to inflate `n`.
- [ ] Report `n`, `mean`, `median`, `SD`, `IQM`, uncertainty (CI / exact sign-flip `p`), catastrophic failure counts, and **all** aborted/failed runs.
- [ ] Multi-fidelity or cross-implementation parity checks enforce explicit shape, finiteness, and tolerance gates—never just log differences.
- [ ] Synthetic benchmarks are permutation-invariant across equivalent channels and non-circular (independent implementations).
- [ ] Hardware timing reports specify device, threads, concurrent load, input size, warm-up, `cuda.synchronize()`, median over repeats, and peak memory.
- [ ] Distinguish `dev smoke`, `small-n pilot (n=2–4)`, and `confirmatory formal run (n>=8–10)`.

## 6. Test Integrity & Anti-Cheating
- [ ] Never delete, weaken, or skip existing tests or edit fixtures/thresholds to hide regressions.
- [ ] Every real bug or audit finding gets a minimal deterministic regression test locking the exact counterexample.
- [ ] Test positive, negative, boundary, and fail-closed rejection cases.
- [ ] Mark CPU-only vs GPU-only tests honestly; do not fake GPU/native/compiled execution with mocks while reporting real parity.
- [ ] Gate checks assert `executed > 0` and `passed >= 1` (all-skipped or empty collection = FAIL).

## 7. Security, Secrets & Git Hygiene
- [ ] Never print, log, or commit tokens, API keys, `.env`, credential helpers, or full env dumps.
- [ ] Never modify global OS configs (`/etc/hosts`, CA certs, shell profiles) to bypass environment issues without explicit authorization.
- [ ] Keep generated outputs, weights, checkpoints, logs, TB events, build dirs, `*.so`, and caches out of Git (never `git add -f`).
- [ ] Before finishing: inspect `git status --short`, `git diff --check`, and confirm no temporary worktree paths or personal absolute paths leak into permanent scripts/docs.
- [ ] Never delete/move/overwrite active training directories or another agent's uncommitted changes.
