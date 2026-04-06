# The Claude↔Codex Handoff Pattern

A multi-model architecture for running Claude and Codex as a coordinated team — not competitors.

## The Core Problem

Most people run Claude and Codex as alternatives. You ask Claude to write code, or you ask Codex to write code. 

The better approach: give each model the role it's actually good at, and use the separation deliberately. I find Claude Opus 4.6 superior as an ideating, planning, and specing model where Codex 5.4 excels at following instructions and doing so fast and efficiently.

## The Generator-Evaluator Pattern

```
Claude (Opus)              Codex (GPT Pro)
─────────────              ───────────────
Planning          →→→      Implementation
Spec writing               Code generation
Review            ←←←      Results
Orchestration              Execution
Commits
```

**Claude is the Evaluator.** Strong at architectural reasoning, spec compliance, review, orchestration. Less strong at speed and volume of code generation.

**Codex is the Generator.** Fast at implementation given a clear spec. Reads `AGENTS.md` natively for project context. Runs with workspace-write sandbox autonomously.

This approach follows good patterns; the model that writes the code shouldn't be the only one reviewing it.

## The Three Principles

### 1. Generator-Evaluator Separation

Codex generates (implementation). Claude evaluates (architecture, spec compliance, quality gates). Don't mix the roles.

### 2. AGENTS.md as Shared Source of Truth

Both runtimes need shared context. The problem: Claude reads `CLAUDE.md`, Codex reads `AGENTS.md`. Different files.

The solution: `AGENTS.md` is an open standard read natively by Codex, Cursor, Copilot, and most AI coding tools. Keep static instructions there — conventions, constraints, build commands. Mirror the key details in your `CLAUDE.md` so Claude has the same foundation. Requires effort to ensure that your agent harnesses (claude.md, agents.md, rules, skills, tools, agents, etc.) are kept in alignent. In this case I use agents.md as the cannonical source, not everything is repeated in claude.md, but points to agents.md.

Dynamic state (what's done, what's next, what decisions were made) lives in shared files both runtimes can read: status files, task lists, decision logs. No sync problems — state lives in files, not model memory. 

### 3. Artifact-Driven Handoff

State lives in files, not context windows. This means:
- Handoffs survive context resets and `/compact`
- Either model can pick up where the other left off
- Long gaps between sessions don't lose state
- The handoff protocol is auditable — it's just a markdown block

## The Handoff Flow

### Claude → Codex (Delegation)

Claude prepares a self-contained implementation prompt. Codex reads `AGENTS.md` for project context and implements.

```bash
codex exec --full-auto --json -C "$(pwd)" - <<'PROMPT'
Implement {specific feature}.

Requirements:
- {requirement 1}
- {requirement 2}

Acceptance criteria:
- {criterion 1}
- {criterion 2}

Key files to read: {file list}
Key files to create/modify: {file list}

Run tests after implementation.
PROMPT
```

The prompt must be **self-contained**. Codex starts fresh — no conversational memory.

### Codex → Claude (Results)

After Codex completes:

1. Parse JSONL output for Codex's summary
2. `git diff` — see exactly what changed
3. Run tests
4. Read changed files — verify against acceptance criteria

Claude either commits or prepares a follow-up prompt.

### Circuit Breaker

3 consecutive delegation failures for the same task → stop. Fix inline or escalate to the user. Don't let autonomous loops iterate endlessly on a broken approach.

## The Review Pattern

At milestones (before committing, before shipping), run parallel external review:

```
Codex review (read-only)     Claude -p (fresh context)
────────────────────────     ────────────────────────
Implementation quality   +   Architectural compliance
Code patterns                Spec adherence
Testing gaps                 Design consistency
Alternative approaches       Documentation accuracy
         ↓                            ↓
              Synthesize findings
              Apply action matrix
              Fix Critical/High issues
```

**The `claude -p` trick:** Starting a fresh `claude -p` session gives you a genuinely independent perspective — no memory of decisions made, no attachment to the current implementation. It catches drift between what you specified and what got built.

**YAGNI enforcement:** Every review prompt includes: *"Do NOT suggest features or scope expansion. Only find problems."* External models love to expand scope. Constrain them explicitly.

## Commit Attribution

When Codex implements and Claude reviews/commits:

```bash
git commit -m "feat(scope): description

Implemented by: Codex (GPT Pro)
Planned by: Claude (Opus)
Co-Authored-By: Codex <noreply@openai.com>"
```

## What This Isn't

Not a plugin. Not a tool. A pattern — principles and practices that work with the tools you already have. The specific runtime invocations are examples, not requirements.

The three skills in this repo (`codex-delegate`, `external-review`, `review-loop`) are Claude Code skills that implement these patterns as slash commands. Use them as-is or adapt them to your workflow.

## Relationship to the Agentic Governance Framework

This pattern is what an agent harness looks like in practice:
- `AGENTS.md` = per-agent constraints and capabilities (Tier 1 governance)
- The review loop = cross-model quality gates (Tier 2 governance)

The [Agentic Governance Framework](https://agf.jessepike.dev) formalizes these patterns into a reference architecture for governing agentic AI systems at scale.
