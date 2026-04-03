---
name: review-loop
description: Runs a full autonomous review cycle — internal self-review iterations, then external multi-model reviews via Codex CLI and Claude -p, incorporating feedback and re-validating until clean. One command, fully automated. Trigger on "run review", "do review", "review this", "full review cycle", or any request for autonomous review before shipping or opening a PR.
---

# Review Loop

One command. Full autonomous review cycle. Internal iterations → external multi-model review → incorporate feedback → verify. Use this before shipping, before a PR, or before any significant commit.

This skill orchestrates the same steps as `external-review` but runs them automatically in sequence. If you want to pick and choose which reviews to run, use `external-review` directly.

## What Happens When You Say "Run Review"

```
Phase 1: Internal Review (2-10 cycles)
  Claude re-reads the artifact and self-evaluates
  Issues found → fix → re-read → repeat until clean
  ↓

Phase 2: External Review (Codex + Claude -p)
  Codex reviews implementation quality
  Claude -p reviews spec compliance (fresh context)
  ↓

Phase 3: Incorporate Feedback
  Fix Critical/High external findings
  ↓

Phase 4: Verification Pass
  Confirm fixes hold, no regressions
  ↓

Phase 5: Report
  Ready / Blocked by {issues}
```

Human intervention only when a Critical + High-complexity issue requires a decision.

---

## Phase 1: Internal Review

Re-read the artifact. Evaluate against your review criteria.

**Cycle rules:**
- Minimum 2 cycles
- Maximum 10 cycles
- Stop when: no Critical/High issues found and minimum met
- Stop early: same issue persists 3+ iterations → structural problem, flag to user
- Stop early: 4+ cycles still finding Critical issues → flag to user

**Important:** Re-read the artifact at the start of every cycle. Don't rely on memory from the prior cycle. Fresh reads catch what accumulated context misses.

**Per cycle:**
1. Re-read the artifact
2. Evaluate against review criteria
3. Assign severity (Critical / High / Low) and complexity (Low / Medium / High)
4. Apply action matrix:
   - Critical/High + Low/Medium complexity → fix immediately
   - Critical/High + High complexity → flag for user, pause
   - Low → log only
5. If fixes made, increment cycle and re-read
6. If clean, proceed to Phase 2

**Log issues** in a table as you go:

| # | Issue | Source | Severity | Complexity | Status | Resolution |
|---|-------|--------|----------|------------|--------|------------|

---

## Phase 2: External Review

Only runs after Phase 1 exits clean. Don't spend external model budget on work with known issues.

**Codex review (implementation perspective):**

```bash
codex exec --sandbox read-only --json --output-last-message /tmp/codex-review.txt \
  -C "$(pwd)" - <<'PROMPT'
Review {artifact or files} for this project.

Read AGENTS.md for project context first.

Evaluate against:
{review criteria}

Report each issue as:
- Severity: Critical, High, or Low
- Location: specific file/section/line
- Description: what's wrong
- Suggestion: how to fix (if obvious)

Do NOT suggest new features, scope expansion, or "nice to haves."
Only flag issues that block or significantly harm what's being shipped.
PROMPT
```

Read result: `cat /tmp/codex-review.txt`

**Claude fresh review (spec compliance perspective):**

```bash
claude -p --output-format json --allowedTools "Read,Grep,Glob" - <<'PROMPT'
You are an independent reviewer with NO prior context about this project.

1. Read AGENTS.md for project overview
2. Read {artifact or files to review}

Evaluate against:
{review criteria}

For each issue:
- Severity: Critical, High, or Low
- Location: specific section or file:line
- Description: what's wrong and why it matters
- Suggestion: how to fix

Do NOT suggest features, additions, or scope changes. Only find problems.
PROMPT
```

**Parse both outputs.** Map to the issue table with source attribution:
- `External-Codex`
- `External-Claude`

**On `claude -p` independence:** This session has no memory of the current conversation. That's the value — it evaluates the artifact without attachment to prior decisions. The review prompt still shapes what it looks for, so include specific criteria, not just "review this."

**YAGNI enforcement:** Include "Do NOT suggest features or scope expansion" in every external review prompt. External models expand scope aggressively without this constraint. It's an instruction you must include — there's no automatic guardrail.

---

## Phase 3: Incorporate Feedback

For each external finding, apply the action matrix:
- Critical/High + Low/Medium complexity → fix immediately
- Critical/High + High complexity → flag for user
- Low → log only

---

## Phase 4: Verification Pass

After incorporating external feedback, run one more internal review:
- Fixes didn't introduce new issues
- All Critical/High issues resolved
- Artifact is consistent

If new Critical/High issues appear, loop back to Phase 1 (uncommon — usually one pass is enough).

---

## Phase 5: Report

```markdown
## Review Complete

**Artifact:** {name}
**Verdict:** Ready / Blocked by {issues}

### Internal Review
- Cycles: {N}
- Issues found: {count by severity}
- Issues fixed: {count}
- Stop reason: {clean / flagged}

### External Review — Codex
- Issues found: {count by severity}
- Unique findings (not caught internally): {count}

### External Review — Claude
- Issues found: {count by severity}
- Unique findings: {count}

### Verification
- Result: {clean / issues remaining}

### Full Issue Log
{consolidated issue table with all sources}

### Recommendation
{Ready to proceed / Specific blockers / Needs human decision on flagged items}
```

---

## Behavioral Notes

These are guidelines the agent follows — not mechanically enforced by the system:

- **Cycle counts** — the 2-10 cycle range and early-stop rules are instructions. Track them explicitly; don't assume they're automatic.
- **Re-reading freshness** — the value of re-reading every cycle is real, but depends on the agent actually doing it, not relying on context from prior cycles.
- **External review budget** — 2-3 rounds is a reasonable limit before escalating to human review. Track rounds explicitly.

---

## When to Use Review Loop vs. External Review

| Use `review-loop` when | Use `external-review` when |
|------------------------|---------------------------|
| Approaching a PR or release | You want a quick second opinion |
| You want the full automated pipeline | You want to choose which review to run |
| Shipping something significant | You've finished `codex-delegate` and want a spot check |
| You want structured reporting | You want to run Codex only, or Claude only |

---

## Important Notes

- **External reviews use existing subscriptions** — Codex via GPT Pro, Claude -p via Claude Max. Zero marginal cost.
- **Human only needed for** Critical + High-complexity issues requiring a decision.
- **`external-review` and `codex-delegate` are independent skills** — this skill implements the same review commands inline, not by calling them as sub-commands. They're complementary, not hierarchical.
