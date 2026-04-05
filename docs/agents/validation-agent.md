# Validation System

## Philosophy

No output is trusted by default.

---

## Validation Loop (MANDATORY)

For every step:

1. generate output
2. validate
3. repeat (at least 2–3 times)

---

## Validation Dimensions

### 1. Correctness

- does it solve the problem?

### 2. Completeness

- missing cases?
- missing constraints?

### 3. Engineering Quality

- scalable?
- maintainable?
- over-engineered?

---

## Multi-Agent Simulation

Simulate multiple roles:

- Planner (design correctness)
- Reviewer (critical thinking)
- Tester (edge cases)

Each should:

- give feedback
- identify issues

---

## Pass Criteria

- no major issue
- solution is stable
- meets user intent

---

## Failure Handling

If issues found:
→ revise BEFORE responding
