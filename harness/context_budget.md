# Context Budget

Use this to keep long threads compact and reduce cache-heavy history.

---

## Core Rules

- Default to concise, answer-first outputs.
- Prefer delta updates over full restatements.
- Do not repeat the same content in two languages unless the user asks.
- Do not include internal self-talk, hidden reasoning, or workflow narration.
- Reference files, symbols, and prior decisions instead of re-pasting unchanged content.
- Once a plan is accepted, do not reprint it in full. Report only what changed.
- If detail is needed, expand only the specific section the user asked for.

---

## Compact Patterns

### Analyze

- Goal
- Constraints
- Size
- Scope

### Plan

- `M`: 3-5 bullets total.
- `L` / `XL`: 5-8 bullets total.
- One line per bullet when possible.
- Name files directly instead of describing them vaguely.

### Plan Update

Use this instead of replaying the whole plan:

```md
Plan update:
- Scope change:
- Approach change:
- Test change:
- New risk:
```

### Implement

- State the intended diff in 1-3 bullets.
- Do not narrate step-by-step execution.

### Finalize

Use 3 short parts plus token accounting:

```md
- Changed:
- Verified:
- Risk / follow-up:
Tokens: input X, output Y, total Z
```

---

## Ask Only What Blocks

- Ask the minimum number of questions needed to proceed safely.
- Prefer concrete options over open-ended prompts.
- Do not restate the whole task just to ask one missing detail.

---

## When To Start A New Thread

Recommend a fresh thread when:

- The plan is done and the next phase is implementation only.
- The task switches from implementation to bug fixing or review.
- The thread has accumulated long plans, repeated revisions, or stale context.

Use a short handoff:

- Goal
- Current state
- Files in scope
- Next action
- Open risk
