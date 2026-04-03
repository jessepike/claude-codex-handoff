# Claude↔Codex Handoff Pattern

A multi-model architecture for running Claude Code and Codex as a coordinated team.

Most people use Claude and Codex as alternatives. This repo shows how to run them together — each doing what it's actually good at.

## The Pattern

**Claude is the Evaluator.** Planning, spec writing, review, orchestration, commits.

**Codex is the Generator.** Implementation, code generation, fast execution against a clear spec.

The model that writes the code shouldn't be the only one reviewing it.

```
Claude (Opus)              Codex (GPT Pro)
─────────────              ───────────────
Planning          →→→      Implementation
Spec writing               Code generation
Review            ←←←      Results
Orchestration
Commits
```

## Three Principles

1. **Generator-Evaluator Separation** — Codex generates, Claude evaluates. Keep the roles distinct.
2. **AGENTS.md as Shared Context** — Both runtimes read from the same source of truth. No sync problems.
3. **Artifact-Driven Handoff** — State lives in files, not context windows. Survives resets, reorgs, long gaps.

## What's in This Repo

### Skills (Claude Code slash commands)

Install in your project's `.claude/skills/` directory:

| Skill | What It Does |
|-------|-------------|
| [`codex-delegate`](skills/codex-delegate/SKILL.md) | Delegate implementation tasks to Codex CLI with structured prompt preparation and result review |
| [`external-review`](skills/external-review/SKILL.md) | Run independent reviews via Codex and/or `claude -p` (fresh context window) |
| [`review-loop`](skills/review-loop/SKILL.md) | Full autonomous review cycle: internal iterations → external multi-model → verify → report |

### Templates

| File | What It Does |
|------|-------------|
| [`AGENTS.md`](AGENTS.md) | Template for shared runtime context — read by Codex automatically, imported by Claude |

### Architecture

| File | What It Does |
|------|-------------|
| [`patterns/claude-codex-handoff.md`](patterns/claude-codex-handoff.md) | Full explanation of the pattern, principles, and flow |

## Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) with Claude Max subscription
- [Codex CLI](https://github.com/openai/codex) (`npm install -g @openai/codex`) with GPT Pro subscription

### Setup

**1. Clone this repo:**

```bash
git clone https://github.com/jessepike/claude-codex-handoff
```

**2. Copy skills into your project:**

```bash
mkdir -p /path/to/your-project/.claude/skills
cp -r claude-codex-handoff/skills/* /path/to/your-project/.claude/skills/
```

Then tell Claude Code where to find them by adding to your project's `.claude/settings.json`:

```json
{
  "skillsDirectory": ".claude/skills"
}
```

Skills become available as `/codex-delegate`, `/external-review`, and `/review-loop` in Claude Code sessions within that project.

**3. Set up `AGENTS.md` in your project root:**

```bash
cp claude-codex-handoff/AGENTS.md /path/to/your-project/AGENTS.md
# Edit it — fill in your project's context, build commands, constraints
```

**4. Import `AGENTS.md` in your `CLAUDE.md`:**

```markdown
@AGENTS.md

## Claude-Specific
<!-- Claude-only additions below -->
```

### Basic Usage

**Delegate implementation to Codex:**
```
/codex-delegate
```
Claude will prepare the prompt, call Codex, and review the results.

**Run a multi-model external review:**
```
/external-review
```
Choose: Codex review, Claude fresh review, or both in parallel.

**Full autonomous review cycle:**
```
/review-loop
```
Internal iterations → external review → incorporate feedback → verify → report.

## The Cost Model

- Codex delegation uses your **GPT Pro subscription** — no additional API cost
- `claude -p` reviews use your **Claude Max subscription** — no additional API cost
- External reviews are effectively free once you have both subscriptions

## Circuit Breakers

Autonomous loops need bounds. Built into the skills:
- **Per-task:** 3 consecutive Codex failures → stop, flag to user
- **Internal review:** 2-10 cycles, stop on clean or 3x same issue
- **External review:** 2-3 rounds until no Critical/High issues remain

## Going Deeper

The full architecture explanation: [patterns/claude-codex-handoff.md](patterns/claude-codex-handoff.md)

The framework that formalizes these patterns at scale: [Agentic Governance Framework](https://agf.jessepike.dev)

## Contributing

Issues and PRs welcome. The pattern is the thing — if you've found variations or improvements, open a discussion.

## License

MIT
