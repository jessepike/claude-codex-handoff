# Claude↔Codex Handoff Pattern

A Claude Code plugin for running Claude and Codex as a coordinated team — each doing what it's actually good at.

Most people use Claude and Codex as alternatives. This is how to run them together.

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

**Claude specifies and validates.** Planning, spec writing, validation, orchestration, commits.

**Codex implements.** Fast code generation against a clear spec, with full project context from `AGENTS.md`.

The model that wrote the spec shouldn't be the only one validating the result.

## Three Principles

1. **Generator-Evaluator Separation** — Codex generates, Claude evaluates. Keep the roles distinct.
2. **AGENTS.md as Shared Context** — Codex reads `AGENTS.md` automatically from your project root. Claude imports it in `CLAUDE.md`. Both runtimes work from the same foundation — conventions, constraints, build commands.
3. **Artifact-Driven Handoff** — State lives in files, not context windows. `status.md` tracks active work. `BACKLOG.md` tracks what's next. `AGENTS.md` Handoff Notes carry per-phase state. Handoffs survive context resets, long gaps, and model switches.

## What's in This Repo

| Item | What It Does |
|------|-------------|
| [`skills/codex-delegate`](skills/codex-delegate/SKILL.md) | The core loop: specify → implement → validate |
| [`CLAUDE.md`](CLAUDE.md) | Claude's operating instructions — imports AGENTS.md, defines the workflow |
| [`AGENTS.md`](AGENTS.md) | Template for shared runtime context |
| [`patterns/claude-codex-handoff.md`](patterns/claude-codex-handoff.md) | Full architecture explanation |

## Prerequisites

- [Claude Code](https://claude.ai/code) with Claude Max subscription
- [Codex CLI](https://github.com/openai/codex) (`npm install -g @openai/codex`) with GPT Pro subscription

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/jessepike/claude-codex-handoff
```

### 2. Install the plugin in Claude Code

**Per session** (try it first):
```bash
claude --plugin-dir /path/to/claude-codex-handoff
```

**Persistent** (once you're ready to keep it):
```bash
claude plugin install /path/to/claude-codex-handoff
```

This makes `/codex-delegate` available as a slash command inside Claude Code.

### 3. Set up your project

Copy `AGENTS.md` and `CLAUDE.md` into your project root and fill them in:

```bash
cp claude-codex-handoff/AGENTS.md /path/to/your-project/AGENTS.md
cp claude-codex-handoff/CLAUDE.md /path/to/your-project/CLAUDE.md
```

- **`AGENTS.md`** — fill in your project's context, conventions, build commands, constraints. Codex reads this automatically. Claude imports it via `@AGENTS.md` in `CLAUDE.md`.
- **`CLAUDE.md`** — already wired to import `AGENTS.md`. Add any project-specific instructions for Claude on top.

Create shared state files:

```bash
touch status.md BACKLOG.md
```

Both runtimes read these to track active work and what's next.

## Usage

```
/codex-delegate    — Specify a task, delegate to Codex, validate the result
```

## Circuit Breaker

3 consecutive Codex failures on the same task → stop. Fix inline or escalate to human.

This is a behavioral guideline built into the skill — not automatic enforcement. Track iteration counts explicitly.

## Cost Model

- Codex runs against your **GPT Pro subscription** — no additional API cost
- Claude runs against your **Claude Max subscription** — no additional API cost

## Going Deeper

Full architecture explanation: [patterns/claude-codex-handoff.md](patterns/claude-codex-handoff.md)

The framework that formalizes these patterns at scale: [Agentic Governance Framework](https://agf.jessepike.dev)

## Contributing

Issues and PRs welcome. If you've found variations, improvements, or corrections to the pattern, open a discussion.

## License

MIT
