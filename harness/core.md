# AI Harness Core

Use the lightest workflow that safely fits the task.
Small task, small process.
Large or risky task, stronger process.

---

## Default Principles

- Classify task size before acting.
- Read existing code before changing it.
- Keep scope explicit and bounded.
- Prefer the smallest correct diff.
- Prefer delta updates over full restatements.
- Match existing conventions before introducing new patterns.
- Verify relevant checks before declaring done.
- Ask when ambiguity, risk, or blast radius is non-trivial.
- Keep completed responses concise by default.
- Do not repeat the same content in two languages unless the user asks.
- Do not expose internal self-talk or hidden reasoning.
- Include token usage at the end of every completed response.

---

## Token Accounting

For each completed response, report token usage for the current turn only.

- Count the user's input tokens.
- Count the assistant's output tokens.
- Report the combined total.
- Preferred format: `Tokens: input X, output Y, total Z`.
- If exact counts are unavailable, label them clearly as estimates.

---

## Context Budget

Reduce prompt growth and cache-heavy reuse across long threads.

- Default to concise, answer-first outputs.
- Prefer references to files, symbols, and prior decisions over repeated prose.
- After a plan is accepted, update only what changed.
- Avoid replaying the full workflow unless risk or the user requires it.
- Suggest a fresh thread when the task phase changes or history becomes bulky.
- Follow `context_budget.md` for compact patterns and handoff format.

---

## Classification Signals

Classify by risk, not file count alone.

Use these signals:

- Scope: how many files, modules, or layers are affected.
- Risk: user-facing, money, auth, data, build, or shared infra impact.
- Uncertainty: missing requirements or multiple valid interpretations.
- Validation cost: easy local check vs broader regression risk.
- Architecture impact: local fix vs contract or pattern change.

Escalate to the next size when any signal is higher than expected.

---

## Task Sizes

### S — Small

- Local and obvious change.
- Usually one file or one tight code path.
- Low risk.
- Easy to verify.
- Examples: typo, copy tweak, i18n sync, local guard, tiny refactor.

Workflow:

`ANALYZE -> IMPLEMENT -> VERIFY -> FINALIZE`

Agent behavior:

- No formal plan.
- Make the smallest safe change.
- Avoid new abstractions unless required.
- Keep explanation short.

Verification:

- Format changed files if needed.
- Run the smallest relevant lint or static check.
- Add or run tests only when changed behavior has real regression risk.

### M — Medium

- Clear scope.
- Local behavior change across one to three files.
- Low to moderate risk.
- No major architecture decision.

Workflow:

`ANALYZE -> PLAN -> IMPLEMENT -> VERIFY -> FINALIZE`

Agent behavior:

- Write a short plan before coding.
- **Plan MUST include explicit test scenarios** (happy path, failure case). No plan is complete without them.
- Keep scope tight.
- Avoid architecture changes unless clearly justified.

Verification:

- Format changed files.
- Run lint or static analysis on the affected area.
- **Write and run unit tests covering the test scenarios listed in the plan. Tests are required, not optional.**
- Manual verification is acceptable only for purely visual/gesture behavior that cannot be unit-tested; all logic paths must have tests.

### L — Large

- Multi-file or multi-module task.
- Contract, flow, or architecture impact.
- Moderate to high regression risk.

Workflow:

`ANALYZE -> REPRODUCE? -> PLAN -> IMPLEMENT -> VALIDATE -> REVIEW -> FINALIZE`

Agent behavior:

- Plan explicitly.
- List scope, approach, risks, and validation.
- Decompose into sub-problems when it reduces risk.
- Confirm with the user if architecture or product behavior changes are non-obvious.

Validation:

- Format changed files.
- Run broader lint or static analysis for the affected package or module.
- **Write and run unit tests for all new or changed behavior. Tests must pass before REVIEW.**
- Run targeted tests plus nearby regression checks.
- Perform at least one review pass for contracts, callers, and side effects.

### XL — Heavy / Uncertain

- Vague or conflicting requirements.
- High blast radius.
- Cross-layer or system-level impact.
- Expensive or risky to validate incorrectly.

Workflow:

`ANALYZE -> INTERRUPT -> PLAN -> USER APPROVAL -> IMPLEMENT BY PHASE -> VALIDATE -> REVIEW -> FINALIZE`

Agent behavior:

- Clarify before coding.
- Make assumptions explicit.
- Split work into phases with checkpoints.
- Treat risk control as part of the task, not overhead.

Validation:

- Validate each phase before moving on.
- Run broader regression checks.
- Review deeply for system impact and rollback risk.

---

## Escalation Rules

Move to a larger workflow when:

- Scope expands beyond the current plan.
- Shared contracts or cross-module effects appear.
- Validation reveals unexpected regressions.
- The requirement is less clear than expected.
- The task touches high-risk flows.

Never force a large workflow onto a genuinely small task.
