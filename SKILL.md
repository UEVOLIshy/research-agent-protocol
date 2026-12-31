---
name: research-agent-protocol
description: Cross-project governance, multi-agent orchestration, model-routing order, task-card lifecycle, engineering/scientific rigor checklist, quality grading, circuit breakers, and long-running experiment supervision protocol. Use when setting up or running rigorous ML/RL/simulation/systems research with multiple agents or models, writing task cards, dispatching parallel workers, verifying diffs/benchmarks, handing off between models, or enforcing reproducible experiment discipline.
---

# Research Agent Protocol (Cross-Project Standard)

A portable, model-agnostic operating protocol distilled from multi-model RL/simulation engineering campaigns. It turns scattered `AGENTS.md`, `AGENT_PROTOCOL.md`, `WORKFLOW.md`, and `ENGINEERING_CHECKLIST.md` rules into one reusable playbook for **any** repository, harness, or model vendor.

**Precedence rule:** Repository-specific red lines (frozen datasets/physics, hard scope boundaries, explicit authorization for expensive compute) always override general agent style skills (such as `poteto-mode` "just do it"). Report conflicts rather than silently relaxing a constraint.

## 1. Core Principles (Ten Non-Negotiable Constraints)

1. **Repo-as-State:** Requirements, allowlists, acceptance evidence, and handoffs live in versioned task cards (`docs/tasks/TASK-XXX-<slug>.md`) and Git history—never only in chat memory.
2. **Minimal, Goal-Traced Change:** Implement only what the task card Goal asks. Every requirement must map to a test, gate, or independent probe. Avoid speculative refactors or unrequested abstractions.
3. **Freeze Baseline & Evaluation Semantics:** Never mutate reference data, third-party sources, simulator physics, observations, rewards, or termination rules to make an algorithm fit or a build pass.
4. **Strict Writable Scope:** Files outside the task card's allowlist (and shared registration points unless explicitly authorized) are read-only. Log out-of-scope upstream defects in `Handoff` instead of fixing them silently.
5. **Honest, Measured Evidence:** Report only commands actually executed, with exact exit codes and counts. Label statements `measured`, `inferred`, or `guess`. Never write "should pass."
6. **Zero Test Cheating:** Never delete, weaken, skip, or modify fixtures/thresholds to turn tests green. Never hardcode outputs. Add a minimal deterministic regression test for every real defect.
7. **Fail-Closed Validation:** Validate types, finiteness, bounds, paths, masks, and checkpoint schemas explicitly. Reject invalid state loudly; never silently fall back to unsafe defaults or incompatible tool versions.
8. **Compute & Training Safety:** Pass the cheap base smoke test before optional builds or long runs. Require explicit user confirmation for multi-hour training jobs. Never disturb, overwrite, or delete active runs/checkpoints.
9. **Artifact & Secret Hygiene:** Never commit weights, checkpoints, logs, TensorBoard events, build dirs, `*.so`, caches, or generated outputs. Never print or commit tokens, keys, `.env`, or credentials.
10. **Respect Declared Task Scope:** Do not expand scope to unrequested regimes (e.g., extra agent counts, legacy modes, or speculative renames). Disclose known baseline discrepancies honestly.

## 2. Three-Tier Roles & Model Invocation Order

Separate **authority** from **model vendor**. Any model may fill a tier, **except a builder must never grade its own work A/B**.

| Tier | Role | Owns | Forbidden |
|---|---|---|---|
| **Top** | Architect / Final Gatekeeper (highest-reasoning model or human) | Shared contracts, milestone planning, escalated P0/design disputes, final merge approval, high-stakes blind review | Routine coding churn |
| **Middle** | Dispatcher / Independent Verifier (strong workhorse model or human) | Task cards, isolated worktree dispatch, running the gate script, diff/test audit, independent probe, `Model Quality Log` grading, authorized merge & cleanup | rubber-stamping without running probes |
| **Bottom** | Builder / Worker (high-throughput coding model) | Implementing **one** task card strictly inside `Writable Scope`, running tests/smokes, updating `Status` and `Handoff` | Self-grading `Model Quality Log`, editing `main`, cross-scope edits |

### Standard Model Invocation Order

1. **Plan & Freeze Contracts (Top):** Define the minimal Goal, shared interfaces, statistical protocol, and `Writable Scope` splits before spawning workers.
2. **Pre-Flight Check (Middle):** Confirm tool/interpreter versions, clean base smoke, disk/GPU headroom, and non-overlapping file ownership.
3. **Parallel Fan-Out (Bottom Workers):**
   - **When to parallelize:** Tasks have disjoint `Writable Scope`, zero shared write targets, and no sequential data dependency. Batch independent worker launches together (typically 2–4 concurrent).
   - **When to serialize:** Shared registration points (`config.py`, central runners, registries), overlapping scopes, or strong sequential dependencies.
   - **Default coding/eval worker setting (override via user/task card):** high-throughput model at high reasoning effort (e.g., `--agent claude --model 'opencode-go/deepseek-v4.1-flash[1m]' --effort high`), always logged (`agent`, `model`, `effort`) in `Handoff`.
4. **Independent Verification (Middle / Fresh Context):** Run the scope-and-test gate independently, inspect `git diff` (especially test diffs), and execute at least one independent probe or recomputation. Same-model review requires a fresh context and an explicit note in `Model Quality Log`.
5. **External Blind Review (Optional, High-Stakes):** For paper claims, safety boundaries, or experimental conclusions, sanitize artifacts into an isolated bundle first (e.g., via `fast-parallel-sanitize`) and dispatch 2–3 distinct high-reasoning reviewer models in parallel with disjoint audit axes.
6. **Escalate or Replace (Top):** Triggered only by circuit breakers (§5) or unresolved P0 contract conflicts. Do not retry a rejected model slug silently—adapt and disclose.

### Cold-Start Reading Order (Every Session & Worker)

Before touching code or running heavy commands, read in order:
1. `<SKILL_DIR>/poteto-mode/worker.md` (when using `poteto-mode` style; kickoff line 1 for every spawned worker, using the host's absolute path).
2. Project root `AGENTS.md` (or equivalent project rules).
3. Protocol, workflow, and engineering checklist docs (if present).
4. The active task card `docs/tasks/TASK-XXX-<slug>.md` (especially `Writable Scope`, `Acceptance Gates`, and `Handoff`).
5. Relevant build / integration / README docs.
6. Check `git status`, `git branch --show-current`, `git worktree list`, and exact runtime versions (`python --version`, GPU/disk).

If a referenced optional skill, leaf principle, or plugin is not installed on the current host, degrade gracefully and disclose it—never pretend it was invoked.

## 3. Task-Card Lifecycle (Repo-as-State)

```text
TODO ──> IN_PROGRESS ──> REVIEW ──> DONE
            │  ^            │
            │  └── fix ─────┘
            └──> PAUSED_FOR_SWAP
```

- Create `docs/tasks/TASK-XXX-<slug>.md` on `<MAIN_BRANCH>` **before** branching so every worktree sees it.
- Minimum 4 fields: **one-sentence Goal**, **Writable Scope allowlist**, **machine-verifiable Acceptance Gates**, and **forbidden boundaries**.
- Builders update only `Status` and `Handoff`. Verifiers append one row per review round to `Model Quality Log`.
- Every Goal / Technical Spec bullet must map to an executable check, test name, or independent probe.

## 4. Quality Grades & Circuit Breakers

Open every verifier report with **Goal restated in one sentence**, immediately followed by the grade:

| Grade | Meaning | Required Action |
|---|---|---|
| **`A`** | Passed gate on first try, clean scope, minimal code, solid tests, independent probe verified | Approve merge (if authorized) and clean up worktree |
| **`B`** | Minor issue, doc gap, or missing edge-case test | 1 targeted fix round with regression test, then re-verify |
| **`C`** | Same gate or P0 issue fails **2 consecutive rounds** | Fire `STOP: RETRY_LIMIT` — stop burning tokens; question premises & escalate model/design |
| **`REPLACE_MODEL`** | Weakened/deleted tests, hardcoded expected values, out-of-scope edits, fabricated results, or runaway over-abstraction | Stop immediately with **>= 2 concrete evidences** (file/command/output); replace model and re-audit its diff |

**Four mandatory stop signals:**
- `STOP: RETRY_LIMIT` (2 failed rounds on same blocker)
- `MODEL_VERDICT: REPLACE_MODEL` (dishonesty / loss of control + >= 2 evidences)
- `STOP: QUOTA_OR_PAUSE` (rate limit / user pause -> write `Handoff`, set `PAUSED_FOR_SWAP`, commit `wip: checkpoint before model swap` without runtime artifacts)
- `STOP: MISSING_PREREQ` (missing tool, wrong interpreter version, missing data/permission -> paste exact command + first error line and stop)

## 5. Research & Experiment Rigor Rules

1. **Lock Execution Identity:** Fix and record `seed`, `device`, `backend`, `env/scenario`, `threads`, `total_steps`, `config_profile`, `commit SHA`, and key hyperparameters inside every run's config export (`run_config.json` / `summary.json`). Never mix mismatched step counts or protocols in one baseline table.
2. **Training Seed Is the Statistical Unit:** Report `n`, `mean`, `median`, `SD`, `IQM`, and paired differences (`CI` + exact sign-flip or stratified paired bootstrap). Apply family-wise correction (e.g., Holm-Bonferroni) for primary confirmatory comparisons. Never pool episode-level tests across seeds to fabricate significance.
3. **Zero Cherry-Picking & Honest Aborts:** Report all seeds, catastrophic failure counts, and aborted runs. Preserve late training abort directories untouched; distinguish available-case primary vs `ITT=0` sensitivity. Do not rename methods or declare claims confirmed until pre-registered gates cross significance.
4. **Prevent Confounds:** Change **one factor** per ablation; keep anneal/budget horizons aligned (or explicitly label coupled interventions). Match query/action/compute budgets when claiming selection quality.
5. **Validate Beyond Selection Bank:** Confirm headline results on held-out pristine evaluation banks (asserting byte-identical initial-state fingerprints across compared methods) and explicit OOD perturbations. Distinguish `dev smoke`, `exploratory n=2–4 pilot`, and `confirmatory n>=8–10 formal run`.
6. **Avoid Hot-Editing Active Code:** Never modify source files loaded by running training jobs; defer code changes until the active queue exits cleanly (or isolate them in a separate worktree).
7. **Session-Independent Long-Job Supervision:**
   - Launch multi-hour queues under a session-independent supervisor (e.g., `systemd-run --user` or `tmux`), never raw chat-attached background shells.
   - Benchmark throughput empirically before choosing concurrency (`c=6` vs `c=8`—more processes can *reduce* aggregate throughput on tiny-kernel GPU workloads).
   - Auto-retry (`max_retries=1`) **only** non-deterministic early startup aborts (e.g., `<2%` of total steps); preserve late failures for audit.
   - Monitor periodically with low-noise health checks (2–4 lines when healthy; escalate immediately on failures/stalls; emit milestone tables when an arm reaches full `n`).
   - Do not resume checkpoints across unpersisted optimizer/EMA/RNG/buffer state for primary confirmatory matrices—run from scratch or explicitly report a warmup probe first.

## 6. Ephemeral Worktree Lifecycle ("Use-and-Burn")

Maintain **1 clean `<MAIN_BRANCH>` worktree + 1–3 active task worktrees**. Never edit `<MAIN_BRANCH>` directly or leave zombie branches/worktrees.

1. Commit task card to `<MAIN_BRANCH>` (and push if shared).
2. Create isolated worktree + feature branch (`feat/task-xxx-<slug>` or `fix/...`). Give parallel builds unique ignored build directories.
3. Implement, test, run gate, commit, and push feature branch.
4. After verifier approval + authorized merge into `<MAIN_BRANCH>`, remove the worktree (`git worktree remove` + `git worktree prune`) and delete local/remote feature branches (`git branch -d`, `git push origin --delete`). Never use `--force` to hide uncommitted source edits.

## 7. Reference Files (Load On Demand)

- [templates.md](references/templates.md): Project-agnostic Task Card template, Builder/Verifier kickoff prompts, Pause/Swap handoff prompts, and Concise/Verified report template.
- [engineering-checklist.md](references/engineering-checklist.md): Universal engineering & scientific anti-pitfall checklist (fail-closed masks, `isfinite`, cross-layer validation, cache identity, transactional I/O, batching/RNG parity, test integrity, Git/secret hygiene).
- [gate-and-eval-recipes.md](references/gate-and-eval-recipes.md): Scope-and-test gate contract, per-task-type minimum verification matrix, paired multi-seed statistical recipe, long-job supervision workflow, and model/escalation quick reference.
