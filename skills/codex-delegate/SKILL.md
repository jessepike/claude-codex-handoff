---
name: codex-delegate
description: Delegates implementation tasks to Codex CLI while Claude retains planning and review. Use when you want to hand off coding work to Codex, delegate implementation, or use your GPT Pro subscription for code generation. Trigger on phrases like "have codex implement this", "delegate to codex", "codex build this", "hand off to codex", "use codex for implementation", or when a spec is ready and you want implementation without manual copy-paste.
---

# Codex Delegate

Hand off implementation tasks to Codex CLI while Claude retains planning, review, and orchestration. Uses your GPT Pro subscription — zero additional API cost.

## Why This Exists

The manual workflow is: Claude writes a spec → you copy-paste to Codex → Codex implements → you copy-paste results back to Claude. This skill automates the middle steps.

## The Specify → Implement → Validate Loop

This is the core pattern:

1. **Specify** — Claude drafts a self-contained implementation prompt with clear requirements and acceptance criteria
2. **Implement** — Codex executes against the spec in your working directory
3. **Validate** — Claude reviews the result: git diff, tests, acceptance criteria

If issues are found, Claude prepares a follow-up prompt and the loop repeats — up to 3 times before escalating.

## Workflow

### Step 1: Specify — Prepare the Prompt

Construct a self-contained implementation prompt. Codex reads `AGENTS.md` automatically for project context, but needs explicit direction on what to build. Include:

- **What to implement** — specific feature, fix, or task
- **Acceptance criteria** — how to know it's done
- **Key files** — which files to read and modify
- **Constraints** — patterns to follow, things to avoid
- **Tests** — what tests to write or run

Format as clear, imperative instructions. Codex starts fresh every time — no conversational memory.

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
- No external auth libraries

Run tests after implementation to verify.
```

### Step 2: Implement — Delegate via Codex CLI

```bash
codex exec --full-auto --json --output-last-message /tmp/codex-result.txt \
  -C "$(pwd)" - <<'PROMPT'
{your prepared prompt here}
PROMPT
```

**Flags explained:**
- `--full-auto` — unattended execution (approval mode: on-request, sandbox: workspace-write)
- `--json` — structured JSONL event stream to stdout
- `--output-last-message /tmp/codex-result.txt` — writes Codex's final response to a file; easier to read than parsing JSONL
- `-C "$(pwd)"` — run in the current project directory
- `-` — read prompt from stdin (avoids shell argument length limits)

**If you need to parse the JSONL stream directly:** The final agent response appears as an `"item.completed"` event where `item.type == "agent_message"` and the text is in `item.text`. Do not look for a `"message"` event — that type does not exist.

**For read-only tasks (reviews, analysis):**
```bash
codex exec --sandbox read-only --json --output-last-message /tmp/codex-result.txt \
  -C "$(pwd)" - <<'PROMPT'
{review prompt}
PROMPT
```

### Step 3: Validate — Review the Results

After Codex completes:

1. **Read the result file** — `cat /tmp/codex-result.txt` for Codex's summary
2. **Run `git diff`** — see exactly what files were created or modified
3. **Run tests** — verify functionality
4. **Read changed files** — confirm the implementation matches the spec and acceptance criteria

### Iterate or Commit

If the implementation passes validation, commit with attribution (see below).

If issues are found, prepare a targeted follow-up prompt addressing the specific gaps and delegate again.

**Circuit breaker:** If 3 consecutive delegations fail for the same task, stop delegating. Fix inline or escalate to the user. This is a behavioral guideline — track it yourself; there is no automatic enforcement.

### Commit with Attribution

```bash
git add <changed files>
git commit -m "feat(scope): description

Implemented by: Codex (GPT Pro)
Planned by: Claude (Opus)
Co-Authored-By: Codex <noreply@openai.com>"
```

## When to Use Codex Delegate

**Use this skill when:**
- You have a clear, written spec (requirements + acceptance criteria are known)
- The task is implementation work — code generation against a defined target
- You want to preserve Claude's context window for planning and validation
- The task doesn't require mid-implementation architectural decisions

**Keep in Claude when:**
- You're still figuring out the approach — spec first, then delegate
- The change is small (< ~20 lines) — overhead isn't worth it
- The task needs Claude-specific tools (MCP servers, browser automation, etc.)
- Architecture decisions will emerge during implementation

**Upgrade to `review-loop` when:**
- You're shipping to production or merging a significant feature
- You want external validation beyond Claude's self-review
- The spec is complex and you want independent verification of spec compliance

## Important Notes

- **Codex reads `AGENTS.md` automatically** — hierarchically from project root. Project conventions, constraints, and build commands are inherited with no extra work.
- **Codex uses GPT Pro subscription** — zero marginal API cost beyond your subscription
- **`--full-auto` = workspace-write sandbox** — Codex can create and modify files, run tests, run shell commands
- **Long prompts via stdin** — the heredoc pattern (`- <<'PROMPT'`) avoids shell argument limits
- **Environment guard** — if `CODEX_SANDBOX` or `CODEX_SESSION_ID` env vars are set, you're already inside Codex. Don't nest calls.
