# research-agent-protocol

A cross-project, model-agnostic multi-agent research & engineering operating protocol packaged as a reusable agent skill.

It consolidates scattered `AGENTS.md`, `AGENT_PROTOCOL.md`, `WORKFLOW.md`, `ENGINEERING_CHECKLIST.md`, and task-card conventions into a single portable playbook with zero repository-specific coupling:

- **[SKILL.md](SKILL.md)** — Core governance rules: 10 non-negotiable agent constraints, 3-tier model-agnostic roles (`Top` / `Middle` / `Bottom`), standard model invocation & escalation order, `Repo-as-State` task-card lifecycle, quality grading (`A` / `B` / `C` / `REPLACE_MODEL`), 4 mandatory circuit breakers, scientific/experiment rigor standards, and ephemeral worktree ("use-and-burn") lifecycle.
- **[references/templates.md](references/templates.md)** — Copy-paste templates for task cards (`TASK-XXX-<slug>.md`), Builder/Verifier kickoff prompts, pause/model-swap handoff prompts, and Concise/Verified report format.
- **[references/engineering-checklist.md](references/engineering-checklist.md)** — Universal engineering & scientific anti-pitfall checklist (fail-closed masks, `math.isfinite`, cross-layer validation, complete execution-identity caches, transactional state/atomic checkpoints, `B=1`/`B>1` batching & RNG symmetry, test integrity, Git & secret hygiene).
- **[references/gate-and-eval-recipes.md](references/gate-and-eval-recipes.md)** — Scope-and-test gate contract, per-task-type minimum verification matrix, paired multi-seed statistical recipe (IQM, exact sign-flip, Holm-Bonferroni, Wilson CI, ITT=0 sensitivity), session-independent GPU queue supervision recipe, and escalation/fallback quick reference.

## Quick Pull / Install

```bash
# Clone directly
git clone https://github.com/UEVOLIshy/research-agent-protocol.git
```

### Install as an agent skill

**Shared library + multi-harness symlinks (recommended):**

```bash
git clone https://github.com/UEVOLIshy/research-agent-protocol.git ~/.config/magpie/library/skills/research-agent-protocol
for d in ~/.gemini/skills ~/.claude/skills ~/.codex/skills; do
  mkdir -p "$d"
  ln -sfn ~/.config/magpie/library/skills/research-agent-protocol "$d/research-agent-protocol"
done
```

**Single harness install:**

```bash
# Antigravity / Gemini CLI
git clone https://github.com/UEVOLIshy/research-agent-protocol.git ~/.gemini/skills/research-agent-protocol

# Antigravity global config dir
git clone https://github.com/UEVOLIshy/research-agent-protocol.git ~/.gemini/config/skills/research-agent-protocol

# Claude Code
git clone https://github.com/UEVOLIshy/research-agent-protocol.git ~/.claude/skills/research-agent-protocol

# Codex
git clone https://github.com/UEVOLIshy/research-agent-protocol.git ~/.codex/skills/research-agent-protocol
```

**Update later:**

```bash
git -C ~/.config/magpie/library/skills/research-agent-protocol pull --ff-only
```
