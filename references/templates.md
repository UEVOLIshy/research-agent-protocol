# Reusable Templates (`research-agent-protocol`)

Replace placeholders (`<SKILL_DIR>`, `<MAIN_BRANCH>`, `<PYTHON>`, `<GATE_SCRIPT>`, `<TASK_ID>`, `<SLUG>`) with your project's actual values.

## 1. Task Card Template (`docs/tasks/TASK-XXX-<slug>.md`)

```markdown
# TASK-XXX: <Concise task title>

- **Status**: `TODO` | `IN_PROGRESS` | `REVIEW` | `PAUSED_FOR_SWAP` | `DONE`
- **Branch**: `feat/task-xxx-<slug>`
- **Owner Tier**: Bottom (Builder) -> Middle (Verifier) -> Top (Escalation only)
- **Depends On**: `None` | `TASK-...`
- **Runtime / Env**: `<interpreter path or conda env>` | `<CPU / GPU>` | `<backend / config profile>`
- **Base Commit**: `<short-sha>`

## 1. Goal (One Sentence)
<Observable deliverable, scope boundary, and what success looks like. Every detail must map to §4.>

## 2. Writable Scope (Strict Allowlist)
- `<path/to/dir/>` (directories MUST end with `/`)
- `<tests/test_target.py>`
- `docs/tasks/TASK-XXX-<slug>.md` (Status and Handoff only; do NOT fill Model Quality Log)

> **Forbidden:** anything outside the allowlist; reference datasets/third-party dirs; core physics/obs/reward/termination semantics; shared registries unless explicitly authorized here; runtime artifacts, checkpoints, logs, build dirs, secrets.

## 3. Technical Specification / Constraints
- **Interface / Data Contract:** <inputs, outputs, shapes, invariants, backward compatibility>
- **Fail-Closed & Edge Cases:** <invalid inputs, missing files, NaN/Inf, B=1 vs B>1, CPU vs GPU, concurrency>
- **Prerequisites / Known Baseline Caveats:** <versions, optional extensions, pre-existing failures>
- **Non-Goals:** <explicit exclusions to prevent scope creep>

## 4. Acceptance Gates (Machine-Verifiable)
- [ ] **Scope & Test Gate:**
  ```bash
  <PYTHON> <GATE_SCRIPT> --base <MAIN_BRANCH> \
    --allow <dir/> --allow <tests/test_target.py> --allow docs/tasks/TASK-XXX-<slug>.md \
    --test <tests/test_target.py>
  ```
  Must exit `0` with `[GATE PASS]` and `TESTS (pytest): rc=0 executed=... passed>=1 failed=0`.
  (`--skip-tests` is allowed ONLY for docs-only changes.)
- [ ] **Base Smoke:** `<exact smoke command>` -> exit `0`.
- [ ] **Focused / Regression Tests:** `<exact test command>` -> exit `0`; record passed/skipped/failed counts.
- [ ] **Task-Specific Verification:** `<e.g., short training smoke, parity bound check, CLI config verification, independent probe>`.
- [ ] **Honest Disclosure:** note skipped/mocked paths, pre-existing discrepancies, and unexecuted checks.

## 5. Handoff
- **Last Agent / Model / Effort**: `<agent> / <model> / <effort>`
- **Last Commit**: `<short-sha>`
- **Completed**:
  - <files created/modified>
- **Evidence**:
  - `<command>` -> exit `<code>` (<counts / key metrics / first error line>)
  - Gate: `<exact summary line>`
  - Artifacts (gitignored): `<paths>`
- **Remaining / Blockers / Out-of-Scope Findings**:
  - <none, or exact repro command + impact + suggested follow-up task>
- **Exact Next Step**:
  - <who, where (worktree/branch), exact command, expected outcome>
- **Active Background Jobs**:
  - <`None`, or supervisor unit/PID, log path, run dir, checkpoint status>

## 6. Model Quality Log (Verifier Only — Never Self-Graded)
| Round | Builder Model | Verifier Model | Grade (`A/B/C/REPLACE_MODEL`) | Gate Result | Notes / Action |
|---|---|---|---|---|---|
| 1 | - | - | - | - | - |
```

## 2. Builder Worker Kickoff Template

```text
Read <SKILL_DIR>/poteto-mode/worker.md before anything else.
Goal: <one-sentence Goal from task card §1>

Task: Read AGENTS.md, project protocol/workflow/checklist docs, and docs/tasks/TASK-XXX-<slug>.md.
Confirm you are in the assigned isolated worktree/branch (never edit <MAIN_BRANCH> directly).
Implement strictly within Writable Scope. Run every gate and smoke listed in §4.
Do not weaken/delete tests, modify frozen semantics/datasets/third-party code, or commit artifacts/secrets.
Do not launch multi-hour training without explicit user approval.

Before reporting:
1. Update only Status and Handoff in docs/tasks/TASK-XXX-<slug>.md (do NOT fill Model Quality Log).
2. Check git status --short and git diff --stat.
3. Report via concise verified format: exact commands, exit codes, passed/skipped/failed counts, first error line (if any), artifact paths, and remaining blockers.
```

## 3. Independent Verifier / Reviewer Kickoff Template

```text
Read <SKILL_DIR>/poteto-mode/worker.md before anything else.
Goal: <one-sentence Goal from task card §1>

Independently verify docs/tasks/TASK-XXX-<slug>.md on its branch/worktree:
1. Re-run <GATE_SCRIPT> with the task card's exact --allow and --test arguments.
2. Review full diff vs <MAIN_BRANCH> (especially test diffs for weakened assertions, skips, or hardcoding) and map every Goal/Spec item to a test or probe.
3. Execute at least one independent probe/recomputation not copied from the builder's report.
4. Append one row to Model Quality Log (note if same-model fresh-context review).
5. Start your report by restating the Goal, immediately followed by Grade: A / B / C / REPLACE_MODEL (with >=2 concrete evidences if REPLACE_MODEL).
6. If approved AND authorized: merge to <MAIN_BRANCH>, remove temporary worktree, delete local/remote feature branch, and mark Status: DONE.
```

## 4. Pause & Model-Swap Prompts

**Pause instruction to outgoing worker:**
```text
Pause immediately. Record Completed, exact Evidence (commands/exit codes/counts/paths), Remaining/Blockers,
Active Jobs (unit/PID/log/run dir/checkpoint), and Exact Next Step in docs/tasks/TASK-XXX-<slug>.md ## Handoff.
Set Status: PAUSED_FOR_SWAP. Commit "wip: checkpoint before model swap" on the feature branch (no runtime artifacts) and push if authorized.
```

**Resume instruction to incoming worker:**
```text
Read <SKILL_DIR>/poteto-mode/worker.md before anything else.
Goal: Resume and complete docs/tasks/TASK-XXX-<slug>.md.
Read AGENTS.md, project workflow/checklist docs, and docs/tasks/TASK-XXX-<slug>.md (focus on ## Handoff),
then inspect `git diff <MAIN_BRANCH>...HEAD` and `git status`.
Re-run the required smoke/tests independently before trusting prior notes, and continue from Exact Next Step.
```

## 5. Concise / Verified Report Template

```text
Goal: <one-sentence restatement>
Status: <DONE / BLOCKED / FIX_NEEDED / REPLACE_MODEL>  (Verifier adds: Grade: A/B/C/REPLACE_MODEL)
Task card: docs/tasks/TASK-XXX-<slug>.md (Status: ...)
Branch @ SHA: <branch> @ <short-sha>

Executed:
- `<command>` -> exit `<code>` (<concise real output / counts>)
- `<test command>` -> exit `<code>`; passed=... skipped=... failed=...

Gate:
- `<gate command>` -> `[GATE PASS] changed=N base=<MAIN_BRANCH>`
- `TESTS (pytest): rc=0 executed=... passed=... skipped=... failed=...`

Artifacts / Run dirs (gitignored):
- <path> (<smoke vs formal run; env/device/backend/profile/seed/steps>)

Evidence labels & caveats:
- Measured: ... | Inferred: ... | Known failures / skipped / mocked / unexecuted: ...

Next step:
- <Exact Next Step>
```
