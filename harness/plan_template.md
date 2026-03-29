# Plan Template

Use a short version for `M`.
Use the full version for `L` and `XL`.

---

## Compact Rules

- Keep bullets short.
- One line per bullet when possible.
- Name files directly.
- Do not duplicate content across languages unless the user asks.
- Do not repeat already accepted requirements.
- If this is a plan revision, use `Plan Update` instead of replaying the whole template.

---

## 1. Goal

- What is changing.
- Why it matters.

---

## 2. Scope

- Files to modify (explicit list).
- Files NOT to modify.
- Modules or layers affected.

---

## 3. Approach

- Default approach.
- Key decision points.
- Why this is the lightest safe solution.
- Keep this section short. Prefer 1-3 bullets.

---

## 4. Test Scenarios (`M` and above) — REQUIRED

List the scenarios the tests must cover. This section is **mandatory** for `M` and above.
A plan without test scenarios is incomplete and must not proceed to IMPLEMENT.
Keep it short — one line per scenario.

```
Happy path: [what works correctly]
Failure case: [most likely way this breaks]
Edge case: [boundary or unexpected input] (L/XL only)
Regression: [existing behavior that must not change] (L/XL only)
```

Each scenario listed here MUST have a corresponding unit test written during IMPLEMENT.
Pure visual / gesture behavior that cannot be unit-tested must be noted explicitly with justification.

---

## 5. Validation

- Checks to run.
- Tests to write and run after implementation.
- Manual verification to perform.
- Name the smallest relevant checks.

---

## 6. Risks

- What could go wrong.
- Mitigation for each risk.
- List only material risks.

---

## 7. Phases (`L` / `XL` only)

Use only when the task benefits from staged execution.

```
Phase 1: [title]
- Goal:
- Files:
- Depends on:
- Done when:

Phase 2: [title]
- Goal:
- Files:
- Depends on:
- Done when:
```

---

## 8. Approval Check (`XL` or non-obvious `L`)

- What needs user confirmation.
- Which options exist.
- Recommended option.

---

## 9. Done When

- How we know it's done.
- How we verify no regression.

---

## Plan Update

Use this when a prior plan already exists.

```md
Plan update:
- Scope change:
- Approach change:
- Test change:
- New risk:
```
