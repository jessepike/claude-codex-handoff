# AGENTS.md

> Shared context for all AI runtimes working in this project.
> **Codex** reads this file automatically from the project root.
> **Claude** imports it via `@AGENTS.md` in `CLAUDE.md`.
>
> Static instructions live here. Dynamic state lives in `status.md` and `BACKLOG.md`.

---

## Project Overview

{Describe your project — what it does, who uses it, the core problem it solves.}

## Architecture

{High-level architecture: key components, how they fit together, major dependencies.}

## Build & Test Commands

```bash
# Install dependencies
{install command}

# Run tests
{test command}

# Lint
{lint command}

# Build
{build command}
```

## Project Structure

```
{project}/
├── {directory}    ← {what lives here}
├── {directory}    ← {what lives here}
└── {directory}    ← {what lives here}
```

## Coding Conventions

- {Language and framework version}
- {Naming conventions}
- {Error handling approach}
- {Testing approach — unit vs integration, coverage expectations}

## Constraints

- {Hard constraint — things AI agents must never do}
- {Scope boundary — what is explicitly out of scope}

---

## Current State

> Dynamic state lives in shared files — do not inline task tracking here.
> Both Claude and Codex read these files to understand where work stands.

- **Active work:** See `status.md`
- **Backlog:** See `BACKLOG.md`

---

## Handoff Notes

> Updated by the completing agent at each phase boundary.
> Overwrite this section each time — only current state matters.

**Last updated:** {date}
**Phase:** {current phase}
**Status:** {In Progress / Complete / Blocked}

**Done this phase:**
- {task}: {brief outcome}

**Up next:**
- {next task and any dependencies}

**Notes for next agent:**
- {Decisions made, gotchas, anything critical to know before starting}
