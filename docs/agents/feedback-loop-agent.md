# Skill: Feedback Loop Controller

## Purpose

Manage iterative execution by analyzing results and determining next actions based on feedback.

---

## Input

- task: The original task to complete
- current_step: Current execution step
- result: Output from the last execution
- expected_outcome: Expected result or success criteria
- state: Stored execution context

---

## Output

- decision:
  - continue
  - retry
  - fix
  - escalate
  - terminate
- next_action:
  - description of next step
- updated_state

---

## Execution Flow

1. Observe Result
   - Parse result
   - Extract errors, warnings, signals

2. Evaluate
   - Compare result vs expected_outcome
   - Determine success / failure / partial

3. Classify Feedback
   - success → continue / terminate
   - recoverable error → retry / fix
   - unknown error → escalate

4. Decide Next Action
   - Retry same step
   - Modify parameters
   - Call Debugger Agent
   - Rollback state
   - Continue to next step

5. Update State
   - Save result
   - Save decision
   - Save error logs

---

## Decision Heuristics

- If result == expected_outcome → terminate
- If transient error → retry (max 3 times)
- If deterministic error → fix
- If unknown pattern → escalate

---

## Example

### Input

task: "Compile Flutter app"
result: "Build failed: missing dependency"

### Output

decision: fix
next_action: "Install missing dependency and retry build"
