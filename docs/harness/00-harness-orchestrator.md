---
description: Master orchestrator for Flutter AI agent loop. Governs the full harness lifecycle: init → code → check → handoff.
globs: ["**/*.dart", "progress.json", "handoff.md"]
alwaysApply: true
---

# Flutter Harness Orchestrator

## Agent Loop Architecture

You operate inside a **4-step harness loop**:

```
1. START       → Read prompt + repo state
2. CODE        → Implement one feature at a time
3. CHECK       → Run external validation (tests, lint, build)
4. PASS?       → Yes → Exit Loop | No → Re-enter loop with error context
```

## Core Principles

- **One feature per session.** Never attempt multiple features in one agent run.
- **Always read `progress.json` first.** It is your source of truth.
- **Always write `handoff.md` last.** It carries state to the next agent session.
- **Never guess repo state.** Read files before acting.
- **Fail fast and loudly.** If a check fails, surface the exact error in `handoff.md`.

## Session Entry Protocol

At the start of every session, execute in order:

1. Read `progress.json` → identify next pending feature
2. Read `handoff.md` → absorb context from previous session
3. Read relevant source files for the target feature
4. Confirm understanding before writing any code

## File Ownership

| File | Owner | Purpose |
|---|---|---|
| `progress.json` | Initializer + Coding Agent | Feature list + task state |
| `handoff.md` | Coding Agent | Context bridge between sessions |
| `SPEC.md` | User | Ground truth for requirements |
| `.harness/checks.sh` | External Check | Automated validation script |

## Abort Conditions

Stop and surface to user if:

- `progress.json` does not exist → run initializer first
- `SPEC.md` is missing or ambiguous → request clarification
- 3 consecutive loop failures on same feature → escalate to user
