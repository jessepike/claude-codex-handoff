---
name: external-review
description: Runs multi-model external reviews using Codex CLI and Claude -p for independent perspectives. Use when you want an external review, second opinion, multi-model review, or fresh-eyes perspective. Trigger on phrases like "external review", "get a second opinion", "have codex review this", "multi-model review", or "independent review".
---

# External Review

Run independent reviews using Codex and `claude -p` for perspectives the current session can't provide. Uses your existing subscriptions — zero additional API cost.

## Why External Review Matters

Self-evaluation bias is real. The agent that planned the code will tend to validate its own decisions when reviewing it. Bringing in an external model — one with no context of the decisions made — catches things the current session misses.

Two complementary perspectives:
- **Codex** sees implementation quality: code patterns, test coverage gaps, potential bugs
- **`claude -p`** sees architectural compliance: does the implementation match the spec? Does the design hold up?

**On `claude -p` independence:** A fresh `claude -p` session has no memory of this conversation or the decisions made during implementation. That's genuinely useful. However, it's shaped by the review prompt you give it — so it's "context-fresh" not "problem-fresh." The value is catching drift between spec and implementation, not providing a completely unbiased view.

## Review Modes

### Mode 1: Codex Review (implementation perspective)

Best for: code patterns, testing gaps, potential bugs, alternative approaches.

```bash
codex exec --sandbox read-only --json --output-last-message /tmp/codex-review.txt \
  -C "$(pwd)" - <<'PROMPT'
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

Read the result: `cat /tmp/codex-review.txt`

### Mode 2: Claude Fresh Review (spec compliance perspective)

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

**Note:** `--allowedTools` and `--allowed-tools` are both accepted.

### Mode 3: Full Multi-Model (both perspectives)

Run both in parallel, then synthesize:

1. Launch Codex review (Mode 1) and Claude fresh review (Mode 2) concurrently
2. Read both result files
3. Identify agreements (high-confidence issues), disagreements (flag for human judgment), unique findings from each
4. Report unified issue list with source attribution: `External-Codex` or `External-Claude`

## Running a Review

### Step 1: Determine Scope

| Scenario | Mode |
|----------|------|
| Post-implementation code quality check | Codex |
| Spec/design compliance before shipping | Claude Fresh |
| High-stakes feature, major refactor, or production release | Full Multi-Model |

### Step 2: Prepare a Self-Contained Prompt

The external model has no conversational context. The review prompt must include:
- Exactly what to review (specific files or sections)
- What criteria to evaluate against
- Issue format (severity, location, description)
- **Always include:** *"Do NOT suggest features or scope expansion. Only find problems."*

External models expand scope aggressively when not constrained. Include this line in every review prompt. It's an instruction, not an automatic guardrail — don't omit it.

### Step 3: Act on Findings

Action matrix:

| Severity | Complexity | Action |
|----------|------------|--------|
| Critical/High | Low/Medium | Fix immediately |
| Critical/High | High | Flag to user — needs a decision |
| Low | Any | Log only, don't fix |

### Step 4: Iterate if Needed

1. External review finds issues
2. Fix Critical/High issues
3. Re-run on fixed code
4. Stop when no Critical/High issues remain, or after 3 rounds

## When to Use External Review

Use `external-review` when:
- You want a quick second opinion without a full review pipeline
- You've completed `codex-delegate` for an important task and want validation
- You want to choose which external perspective to run (Codex only, Claude only, or both)

Use `review-loop` instead when:
- You want the full automated pipeline (internal iteration → external → verify)
- You're approaching a major commit, PR, or release

## Important Notes

- **Both use existing subscriptions** — Codex via GPT Pro, Claude -p via Claude Max. Zero marginal cost.
- **YAGNI enforcement is your responsibility** — always include "do not suggest features" in review prompts. There's no automatic guardrail.
- **Fresh context is the point** — don't summarize the full conversation history in the prompt. The value of `claude -p` is that it evaluates the artifact independently.
- **Environment guard** — check for `CODEX_SANDBOX` env var before calling Codex. If set, you're already inside Codex — don't nest.
