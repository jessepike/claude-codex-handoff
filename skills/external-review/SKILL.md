---
name: external-review
description: Runs multi-model external reviews using Codex CLI and Claude -p for independent perspectives. Use when you want an external review, second opinion, multi-model review, or fresh-eyes perspective. Trigger on phrases like "external review", "get a second opinion", "have codex review this", "multi-model review", or "independent review".
---

# External Review

Run independent reviews using Codex and `claude -p` for perspectives the current session can't provide. Uses your existing subscriptions — zero additional API cost.

## Why External Review Matters

Self-evaluation bias is real. The agent that wrote the code reliably overestimates its quality. Separating **Generator** from **Evaluator** produces better outcomes — external review implements that separation using your existing subscriptions.

The key insight: `claude -p` starts a completely fresh context window. It has no memory of the current session, no attachment to decisions already made. That's a genuinely independent perspective from the same model.

## Review Modes

### Mode 1: Codex Review (GPT Pro perspective)

Best for: implementation quality, code patterns, testing gaps, alternative approaches.

**Targeted review of specific files or concerns:**
```bash
codex exec --sandbox read-only --json -C "$(pwd)" - <<'PROMPT'
Review the following files for {specific concern}:
- {file1}
- {file2}

Focus on:
- {review dimension 1}
- {review dimension 2}

Report each issue with:
- Severity: Critical, High, or Low
- Location: specific file and line
- Description: what's wrong
- Suggestion: how to fix

Do NOT suggest new features or scope expansion. Only flag problems.
PROMPT
```

### Mode 2: Claude Fresh Review (independent Claude perspective)

Best for: architectural review, spec compliance, design quality, documentation accuracy.

```bash
claude -p --output-format json --allowedTools "Read,Grep,Glob" - <<'PROMPT'
You are an independent reviewer with NO prior context about this project.

1. Read AGENTS.md for project context
2. Read {artifact or files to review}
3. Evaluate against these criteria:
   {criteria list}

Report each issue with:
- Severity: Critical, High, or Low
- Location: specific section or file:line
- Description: what's wrong and why it matters
- Suggestion: how to fix

Do NOT suggest features, additions, or scope changes. Only find problems.
PROMPT
```

### Mode 3: Full Multi-Model Review (both perspectives)

Run Codex and Claude -p in parallel, then synthesize:

1. **Launch both** — Codex for implementation quality, Claude -p for architecture/spec compliance
2. **Collect results** — parse JSON output from both
3. **Synthesize** — identify agreements (high-confidence issues), disagreements (need human judgment), unique findings from each
4. **Report** — unified issue list with source attribution (`External-Codex`, `External-Claude`)

## Running a Review

### Step 1: Determine Scope

What's being reviewed?
- **Code review** — implementation quality after a build phase (use Codex Review)
- **Design/spec review** — feasibility, completeness, consistency (use Claude Fresh)
- **Pre-release review** — full coverage before shipping (use Full Multi-Model)
- **Quick sanity check** — fast validation on a specific concern (use Codex Review)

### Step 2: Prepare the Review Prompt

The review prompt must be self-contained. The external model has no conversational context. Include:
- Exactly what to review (specific files, artifacts, code sections)
- What criteria to evaluate against
- Issue format to use (severity, location, description)
- YAGNI enforcement: *"Do NOT suggest features or scope expansion. Only find problems."*

### Step 3: Execute and Parse

Run the review command for the chosen mode. Extract issues from the output.

### Step 4: Act on Findings

Apply the action matrix:

| Severity | Complexity | Action |
|----------|------------|--------|
| Critical/High | Low/Medium | Fix immediately |
| Critical/High | High | Flag to user — needs a decision |
| Low | Any | Log only, don't fix |

### Step 5: Iterate if Needed

For thorough reviews, run multiple rounds:
1. External review identifies issues
2. Fix Critical/High issues
3. Re-run on the fixed code
4. Stop when no Critical/High issues, or after 3 rounds

## When to Use Which Mode

| Scenario | Mode | Why |
|----------|------|-----|
| Post-implementation code review | Codex | GPT excels at code pattern analysis |
| Pre-merge artifact review | Claude Fresh | Architectural/spec compliance |
| High-stakes feature or major refactor | Full Multi-Model | Maximum coverage, cross-validated |
| Quick sanity check | Codex | Fastest, targeted read-only review |

## Important Notes

- **Both use existing subscriptions** — Codex via GPT Pro, Claude -p via Claude Max. Zero marginal cost.
- **YAGNI enforcement** — always include "do not suggest features" in review prompts. External models love to expand scope.
- **Fresh context is the point** — don't pass full conversation history. The value is the independent perspective.
- **Environment guard** — check for `CODEX_SANDBOX` env var before calling Codex. If set, you're already inside Codex — don't nest.
- **Claude -p inherits global `~/.claude/CLAUDE.md`** but starts a fresh conversation. Point it at `AGENTS.md` for project context.
