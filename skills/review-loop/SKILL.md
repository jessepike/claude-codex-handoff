---
name: review-loop
description: Runs a full autonomous review cycle — internal self-review iterations, then external multi-model reviews via Codex CLI and Claude -p, incorporating feedback and re-validating until clean. One command, fully automated. Trigger on "run review", "do review", "review this", "full review cycle", or any request for autonomous review iterations before shipping or committing.
---

# Review Loop

One command. Full autonomous review cycle. Internal iterations → external multi-model review → feedback incorporation → verification. Come back when it's done.

## What Happens When You Say "Run Review"

```
Phase 1: Internal Review (2-10 cycles)
  ↓ issues found → fix → re-review → repeat until clean

Phase 2: External Review (Codex + Claude -p in parallel)
  ↓ fresh perspectives from different models

Phase 3: Incorporate Feedback
  ↓ fix Critical/High external findings

Phase 4: Verification Pass
  ↓ confirm fixes hold, no regressions

Phase 5: Report
  → Ready / Blocked by {issues}
```

Human intervention only when a Critical + High-complexity issue requires a decision.

---

## Phase 1: Internal Review

Read the artifact fresh. Evaluate against the review criteria for what you're reviewing.

**Cycle rules:**
- Minimum 2 cycles
- Maximum 10 cycles
- Stop when: no Critical/High issues found AND minimum met
- Stop early if: same issue persists 3+ iterations → structural problem, flag to user
- Stop early if: 4+ cycles with Critical issues still present → flag to user

**Per cycle:**
1. Re-read the artifact (don't rely on memory — re-read every cycle)
2. Evaluate against review criteria
3. Assign severity (Critical / High / Low) and complexity (Low / Medium / High)
4. Apply action matrix:
   - Critical/High + Low/Medium complexity → fix immediately
   - Critical/High + High complexity → flag for user, pause loop
   - Low → log only, don't fix
5. If fixes made, increment cycle and re-review
6. If clean, proceed to Phase 2

**Log everything** in an issue table:

| # | Issue | Source | Severity | Complexity | Status | Resolution |
|---|-------|--------|----------|------------|--------|------------|

---

## Phase 2: External Review

Only runs after Phase 1 exits clean. Don't spend external model budget on known-broken work.

**Codex review (implementation/patterns perspective):**

```bash
codex exec --sandbox read-only --json -C "$(pwd)" - <<'PROMPT'
Review {artifact or files} for this project.

Read AGENTS.md for project context first.

Evaluate against:
{review criteria for what you're shipping}

Report each issue as:
- Severity: Critical, High, or Low
- Location: specific file/section/line
- Description: what's wrong
- Suggestion: how to fix (if obvious)

Do NOT suggest new features, scope expansion, or "nice to haves."
Only flag issues that block or significantly harm what's being shipped.
PROMPT
```

**Claude fresh review (architectural/spec perspective):**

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

**Parse both outputs.** Map findings to the issue table with source attribution:
- `External-Codex`
- `External-Claude`

---

## Phase 3: Incorporate Feedback

For each external finding, apply the same action matrix:
- Critical/High + Low/Medium complexity → fix immediately
- Critical/High + High complexity → flag for user
- Low → log only

---

## Phase 4: Verification Pass

After incorporating external feedback, run one more internal review cycle:
- Verify fixes didn't introduce new issues
- Confirm all Critical/High issues are resolved
- Check consistency across the artifact

If new Critical/High issues emerge, loop back to Phase 1 (rare — usually 1 verification pass is enough).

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

## YAGNI — Enforced at Every Phase

Internal and external — every review applies this constraint:
- Only flag issues that block or significantly harm what's being shipped
- Do NOT suggest features, additions, or "nice to haves"
- Reviewers are validators, not consultants
- If something is explicitly out of scope, respect it

---

## Important Notes

- **This is the primary review entry point.** `codex-delegate` and `external-review` are building blocks that this skill orchestrates.
- **External reviews use existing subscriptions** — Codex via GPT Pro, Claude -p via Claude Max. Zero marginal cost.
- **Human only needed for** Critical + High-complexity issues requiring a decision.
- **Re-read artifacts every cycle** — don't trust context from prior cycles. Fresh reads catch what memory misses.
