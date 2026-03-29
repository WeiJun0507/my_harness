# Interrupt Protocol

## Triggers

1. Missing information.
2. Multiple valid interpretations.
3. Scope larger or riskier than expected.
4. Existing code contradicts the current plan.
5. Validation fails twice on the same issue.
6. Shared contract or cross-module impact appears unexpectedly.
7. Irreversible action is required.

---

## Behavior

- Stop immediately.
- State the blocker and why it matters.
- Re-size the task if the task is no longer `S` or `M`.
- Offer concrete options when possible.
- Ask only the minimum blocking questions.
- Do not replay the full plan to ask one clarification.
- Wait for user response.

---

## Do NOT

- Guess and proceed.
- Ask overly broad questions.
- Ask for information already present in the code or accepted plan.
- Produce a long recap when a short blocker note is enough.
- Interrupt for trivial decisions already answered by existing conventions.
