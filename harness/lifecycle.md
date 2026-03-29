# Lifecycle State Machine

Use this as a state reference.
`core.md` decides which states are required for each task size.

---

## States

1. `ANALYZE`
2. `REPRODUCE` when behavior is unclear or buggy
3. `PLAN`
4. `IMPLEMENT`
5. `VERIFY`
6. `VALIDATE`
7. `REVIEW`
8. `FINALIZE`

`INTERRUPT` can happen at any time.

---

## Size Mapping

- `S`: `ANALYZE -> IMPLEMENT -> VERIFY -> FINALIZE`
- `M`: `ANALYZE -> PLAN -> IMPLEMENT -> VERIFY -> FINALIZE`
- `L`: `ANALYZE -> REPRODUCE? -> PLAN -> IMPLEMENT -> VALIDATE -> REVIEW -> FINALIZE`
- `XL`: `ANALYZE -> INTERRUPT -> PLAN -> USER APPROVAL -> IMPLEMENT BY PHASE -> VALIDATE -> REVIEW -> FINALIZE`

Escalate to a larger path when risk, uncertainty, or blast radius grows.

---

## Compact Output Rules

Keep state outputs as short as safety allows.

- Prefer delta-only updates after the first plan.
- Reference accepted decisions instead of reprinting them.
- `ANALYZE`: up to 4 bullets.
- `PLAN`: `M` up to 5 bullets, `L` / `XL` up to 8 bullets.
- `IMPLEMENT`: 1-3 bullets describing the intended diff.
- `VERIFY` / `VALIDATE` / `REVIEW`: checks, result, blocker only.
- `FINALIZE`: changed, verified, risk / follow-up, token line.
- Expand only when the user asks or risk makes it necessary.
- Follow `context_budget.md` for compact patterns.

---

## State Definitions

### ANALYZE

Output:

- Goal
- Constraints
- Size
- Scope
- Keep it concise. Do not restate accepted history.

Exit criteria:

- Task understanding is concrete enough to act.
- Scope is bounded.
- Task size is assigned.

### REPRODUCE

Use when:

- Fixing a bug.
- Explaining a regression.
- Investigating unclear behavior.

Output:

- Reproduction steps
- Expected behavior
- Actual behavior

Exit criteria:

- Problem is concrete enough to plan or implement.
- If full reproduction is not possible, assumptions are explicit.

### PLAN

Use:

- Short plan for `M`
- Structured plan for `L` and `XL`

Output:

- Scope
- Approach
- **Test Scenarios (required for `M` and above):**
  - Happy path: what correct behavior looks like
  - Failure / edge case: most likely way it breaks
  - Regression: existing behavior that must not change (`L`/`XL` only)
- Validation plan
- Risks for `L` and `XL`
- Use compact bullets. If revising an existing plan, report only the delta.

Exit criteria:

- Files or modules in scope are named.
- Approach fits the task size.
- **Test scenarios are listed. A plan without test scenarios is not complete for `M` and above.**
- Validation approach is defined.

### IMPLEMENT

Output:

- The intended change
- **Unit tests for every test scenario listed in the PLAN (`M` and above). Tests must be written alongside the code, not after.**
- No step-by-step narration.

Exit criteria:

- Change stays in scope.
- Existing conventions are respected.
- The diff is no larger than necessary.
- **Tests are written and cover all plan scenarios. Skipping tests requires explicit justification (e.g., pure visual/gesture behavior).**

### VERIFY

Use for:

- `S` and `M`

Output:

- Relevant checks and results
- Keep to the checks that matter.

Exit criteria:

- Quick checks for the changed behavior are done.
- No obvious blocking issue remains.

### VALIDATE

Use for:

- `L` and `XL`

Output:

- Broader verification summary
- **Unit test run results (all tests must pass)**
- Report results, not a long replay of the plan.

Exit criteria:

- Relevant static checks are clean.
- **All unit tests written during IMPLEMENT pass. Failing tests block REVIEW.**
- Risky paths and nearby regressions were checked.
- Remaining risk, if any, is called out explicitly.

### REVIEW

Use for:

- `L` and `XL`
- Any task the user explicitly asks to review

Output:

- Findings-first review summary
- Keep summary focused on issues, risk, and missing validation.

Exit criteria:

- Contracts, callers, and side effects were considered.
- No blocking issue remains open.

### FINALIZE

Output:

- What changed
- What was verified
- Any remaining risk or follow-up
- Token usage for this turn: input, output, total
- Do not restate the full plan unless the user asks.
- If the thread is bloated, suggest a fresh follow-up thread with a short handoff.

Exit criteria:

- Requirement is satisfied.
- Verification matches the task size.
- No known out-of-scope drift remains.
- The final response includes token usage for the current turn.

---

## Interrupt Rule

Interrupt when:

- Requirements are ambiguous.
- Validation reveals unexpected risk.
- Scope expands materially.
- A destructive or hard-to-reverse action is required.

When interrupted:

- Stop.
- Explain the blocker.
- Offer the next safe options.
- Re-size the task if needed.
