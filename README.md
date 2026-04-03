# Claude↔Codex Handoff Pattern

A multi-model architecture for running Claude Code and Codex as a coordinated team.

Most people use Claude and Codex as alternatives. This repo shows how to run them together — each doing what it's actually good at.

## The Core Loop: Specify → Implement → Validate

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Claude                          Codex                     │
│   ──────                          ─────                     │
│                                                             │
│   1. SPECIFY                                                │
│   Write a self-contained                                    │
│   implementation prompt     ──→   Reads AGENTS.md           │
│   (requirements, acceptance        for project context      │
│    criteria, constraints)                                   │
│                                                             │
│                             ──→   2. IMPLEMENT              │
│                                   Executes in your          │
│                                   working directory         │
│                                                             │
│   3. VALIDATE               ←──   Returns result            │
│   git diff, tests,                                          │
│   acceptance criteria                                       │
│                                                             │
│   ✓ Pass → commit                                           │
│   ✗ Fail → refine prompt, repeat (max 3x)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Claude is the Evaluator.** Planning, spec writing, validation, orchestration, commits.

**Codex is the Generator.** Implementation, code generation, fast execution against a clear spec.

The model that wrote the spec shouldn't be the only one validating the result.

## Three Principles

1. **Generator-Evaluator Separation** — Codex generates, Claude evaluates. Keep the roles distinct.
2. **AGENTS.md as Shared Context** — Codex reads `AGENTS.md` automatically from your project root. This is your shared source of truth: conventions, constraints, build commands. Both runtimes work from the same foundation.
3. **Artifact-Driven Handoff** — State lives in files, not context windows. Handoffs survive context resets, long gaps, and model switches.

## What's in This Repo

| Item | What It Does |
|------|-------------|
| [`skills/codex-delegate`](skills/codex-delegate/SKILL.md) | The core loop: specify → implement → validate |
| [`skills/external-review`](skills/external-review/SKILL.md) | Multi-model review: Codex or Claude -p for independent perspectives |
| [`skills/review-loop`](skills/review-loop/SKILL.md) | Full review pipeline: internal iterations → external review → verify → report |
| [`AGENTS.md`](AGENTS.md) | Template for shared runtime context |
| [`patterns/claude-codex-handoff.md`](patterns/claude-codex-handoff.md) | Full architecture explanation |

## When to Use Each Skill

```
Daily work on a feature task
  → /codex-delegate
    (specify the task, Codex implements, Claude validates, commit)

Quick second opinion on an implementation
  → /external-review
    (choose: Codex review, Claude fresh review, or both)

Before a PR, release, or significant commit
  → /review-loop
    (internal iterations → external multi-model → verify → report)
```

**The pattern:** `codex-delegate` is your everyday loop. `external-review` and `review-loop` are quality gates you layer on for higher-stakes work. You don't need all three for every task.

## Prerequisites

- [Claude Code](https://claude.ai/code) with Claude Max subscription
- [Codex CLI](https://github.com/openai/codex) (`npm install -g @openai/codex`) with GPT Pro subscription

## Installation

### 1. Clone this repo

```bash
git clone https://github.com/jessepike/claude-codex-handoff
```

### 2. Load as a plugin in Claude Code

**Per session** (try it first):
```bash
claude --plugin-dir /path/to/claude-codex-handoff
```

**Persistent** (once you're ready to keep it):
```bash
claude plugin install /path/to/claude-codex-handoff
```

Skills become available as `/codex-delegate`, `/external-review`, and `/review-loop` inside Claude Code.

### 3. Set up AGENTS.md in your project

Copy the template and fill it in:
```bash
cp claude-codex-handoff/AGENTS.md /path/to/your-project/AGENTS.md
# Edit it — add your project's context, build commands, conventions, constraints
```

Codex reads this file automatically from your project root. No configuration needed.

### 4. Add project context to your CLAUDE.md

In your project's `CLAUDE.md`, add the key details from `AGENTS.md` — build commands, conventions, constraints. Both files serve the same purpose for their respective runtimes; keep them in sync as your project evolves.

## Usage

```
/codex-delegate    — Specify a task, delegate to Codex, validate the result
/external-review   — Get a Codex or Claude -p review of specific files/artifacts
/review-loop       — Full review pipeline before shipping
```

## Cost Model

- Codex delegation uses your **GPT Pro subscription** — no additional API cost
- `claude -p` reviews use your **Claude Max subscription** — no additional API cost
- External reviews are effectively free once you have both subscriptions

## Circuit Breakers

Autonomous loops need bounds. Built into the skills as behavioral guidelines:
- **Per-task:** 3 consecutive Codex failures → stop, fix inline or escalate
- **Internal review:** 2-10 cycles, stop when clean or same issue repeats 3×
- **External review:** up to 3 rounds before escalating to human

These are instructions the agent follows — not automatic enforcement. Track iteration counts explicitly.

## Going Deeper

Full architecture explanation: [patterns/claude-codex-handoff.md](patterns/claude-codex-handoff.md)

The framework that formalizes these patterns at scale: [Agentic Governance Framework](https://agf.jessepike.dev)

## Contributing

Issues and PRs welcome. The pattern is the thing — if you've found variations, improvements, or corrections, open a discussion.

## License

MIT
