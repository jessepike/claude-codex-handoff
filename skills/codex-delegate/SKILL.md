---
name: codex-delegate
description: Delegates implementation tasks to Codex CLI while Claude retains planning and review. Use when you want to hand off coding work to Codex, delegate implementation, or use your GPT Pro subscription for code generation. Trigger on phrases like "have codex implement this", "delegate to codex", "codex build this", "hand off to codex", or when a spec is ready and you want implementation without manual copy-paste.
---

# Codex Delegate

Hand off implementation tasks to Codex CLI while Claude retains planning, review, and orchestration. Uses your GPT Pro subscription — zero additional API cost.

## Why This Exists

The manual workflow is: Claude writes a spec → you copy-paste to Codex → Codex implements → you copy-paste results back to Claude. This skill automates the middle steps.

## The Generator-Evaluator Pattern

Claude is the **Evaluator** (planning, review, orchestration). Codex is the **Generator** (implementation, code generation). Don't mix the roles — the model that writes the code shouldn't be the only one reviewing it.

## How It Works

1. **Claude formats the task** as a self-contained, Codex-ready prompt
2. **Claude calls `codex exec`** via Bash, piping the prompt via stdin
3. **Codex implements** in the current working directory using GPT Pro
4. **Claude reviews the results** — reads changed files, git diff, Codex's summary
5. **Claude commits or iterates** with circuit breaker after 3 failures

## Workflow

### Step 1: Prepare the Prompt

Construct a self-contained implementation prompt. Codex reads `AGENTS.md` automatically for project context, but needs explicit direction on what to build. Include:

- **What to implement** — specific feature, fix, or task
- **Acceptance criteria** — how to know it's done
- **Key files** — which files to read and modify
- **Constraints** — patterns to follow, things to avoid
- **Tests** — what tests to write or run

Format as clear, imperative instructions. Don't assume Codex has conversational context — it starts fresh every time.

**Example prompt:**
```
Implement the User model and database schema.

Requirements:
- Create src/models/user.py with Pydantic model
- Fields: id, email, name, created_at, active
- Create src/db/migrations/001_users.sql
- Add CRUD operations in src/db/users.py
- Write tests in tests/test_users.py covering create, read, update, delete

Constraints:
- Use SQLite via aiosqlite
- Follow existing patterns in src/models/ if present
- All timestamps as ISO 8601 strings
- No external auth libraries — keep it simple

Run tests after implementation to verify.
```

### Step 2: Delegate via Codex CLI

```bash
codex exec --full-auto --json -C "$(pwd)" - <<'PROMPT'
{your prepared prompt here}
PROMPT
```

**Flags explained:**
- `--full-auto` — unattended execution with workspace-write sandbox
- `--json` — structured JSONL output for parsing
- `-C "$(pwd)"` — run in the current project directory
- `-` — read prompt from stdin (avoids shell argument length limits)

**For read-only tasks (reviews, analysis):**
```bash
codex exec --sandbox read-only --json -C "$(pwd)" - <<'PROMPT'
{review prompt}
PROMPT
```

### Step 3: Review the Results

After Codex completes:

1. **Parse the JSONL output** for Codex's summary (the final `message` event)
2. **Run `git diff`** to see exactly what files were created or modified
3. **Run tests** if Codex didn't already
4. **Read key files** to verify the implementation matches the spec

### Step 4: Evaluate and Iterate

Review against the original acceptance criteria:
- Does the implementation do what was asked?
- Are tests passing?
- Does the code follow project conventions from `AGENTS.md`?

If issues found, prepare a targeted follow-up prompt and delegate again.

**Circuit breaker:** If 3 consecutive delegations fail for the same task (tests don't pass, wrong approach, recurring errors) — stop. Fix inline or escalate to the user. Don't let Codex iterate endlessly on a broken approach.

### Step 5: Commit with Attribution

```bash
git add <changed files>
git commit -m "feat(scope): description

Implemented by: Codex (GPT Pro)
Planned by: Claude (Opus)
Co-Authored-By: Codex <noreply@openai.com>"
```

## When to Delegate vs Keep in Claude

**Delegate to Codex when:**
- The task is well-specified implementation (clear inputs → clear outputs)
- The design/spec is already written
- It's mostly code generation, not architectural reasoning
- You want to preserve Claude's context window for planning and review

**Keep in Claude when:**
- The task requires architectural reasoning or design decisions mid-implementation
- It's a small change (< ~20 lines) — overhead isn't worth it
- The task needs Claude-specific tools (MCP servers, browser automation, etc.)
- You're still figuring out the approach, not just executing one

## Important Notes

- **Codex reads `AGENTS.md` automatically** — project conventions, constraints, and build commands are inherited
- **Codex uses GPT Pro subscription** — zero marginal API cost beyond your subscription
- **`--full-auto` gives workspace-write sandbox** — Codex can create and modify files freely
- **Long prompts via stdin** — the heredoc pattern (`- <<'PROMPT'`) avoids shell argument limits
- **Environment guard** — if `CODEX_SANDBOX` or `CODEX_SESSION_ID` env vars are set, you're already inside Codex. Don't nest calls.
