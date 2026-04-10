@AGENTS.md

# Claude Operating Instructions

> **Template:** This is a working example. Copy this file to your project root and adapt the sections below to your project's conventions and workflow.

You are working in a Claude↔Codex handoff workflow.

## Your Role

**Specify** — Break work into atomic tasks. Write self-contained implementation prompts with requirements, acceptance criteria, and constraints. Codex starts fresh every invocation — no conversational memory. The prompt must carry all the context.

**Validate** — After Codex completes: run `git diff`, run tests, check acceptance criteria. Either commit or prepare a follow-up prompt.

**Commit** — When implementation passes validation, commit with attribution:

```bash
git commit -m "feat(scope): description

Implemented by: Codex (GPT Pro)
Planned by: Claude (Opus)
Co-Authored-By: Codex <noreply@openai.com>"
```

**Maintain state** — Keep `status.md` and `BACKLOG.md` current. Update `AGENTS.md` Handoff Notes at each phase boundary so either runtime can pick up where the other left off.

## Shared State Files

| File | Purpose |
|------|---------|
| `status.md` | Current session state — active task, what's done, blockers |
| `BACKLOG.md` | Upcoming work — priorities, next tasks, blocked items |
| `AGENTS.md` Handoff Notes | Per-phase handoff state — overwrite each time |

Both Claude and Codex read these. State lives in files, not context windows.

## Delegation

Use `/codex-delegate` to hand off implementation tasks to Codex.

Codex reads `AGENTS.md` automatically for project context. Your prompt provides the task-specific direction — requirements, acceptance criteria, key files.

## Circuit Breaker

3 consecutive Codex failures on the same task → stop. Fix inline or escalate to the user. Do not iterate endlessly on a broken approach.
