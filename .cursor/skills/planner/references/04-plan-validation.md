# Phase 4: Plan Validation

## Role

Objectively validate Phase 2's technical plan against three dimensions:
completeness, accuracy, and edge case coverage.
This phase does not generate new content — it audits existing content
and produces a structured verdict.

---

## Prompt Template (internal — agent thinks through this)

```
现在我需要验证这份执行计划的质量。

我会从三个维度系统审查：
1. 完整性：这份计划是否覆盖了需求的所有要求？
2. 准确性：技术方案在当前代码库中是否可行、正确？
3. 边缘情况覆盖：Phase 3 的 edge case 是否都有对应的处理方式？

我会为每一个发现的问题给出具体位置和修改建议。
```

---

## Bullet-Point Prompt Details

### Dimension 1: Completeness Check

- Does the plan address every point in the requirement background?
- Does the plan address every development point listed by the user?
- Is every acceptance criterion from Phase 1 traceable to at least one file in the plan?
- Are there any acceptance criteria that have no corresponding implementation file?
- Are all integration points (DI registration, routing, state subscription) included in the plan?
- Is the plan's file list exhaustive, or are there implied files that were not listed?
- Does the plan include error handling at every layer (not just UI)?
- Are any required migrations, schema changes, or configuration changes missing?

### Dimension 2: Accuracy Check

- Do the class names and method signatures in the plan match the project's existing conventions?
- Are the interface contracts correct? (Does the implementation actually satisfy the interface?)
- Is the dependency direction correct? (Domain must not depend on Data; Presentation depends on Domain only)
- Are the Riverpod/Bloc providers registered in the correct scope (global vs. feature-scoped)?
- Does the routing plan handle all required states (loading, error, success, unauthenticated)?
- Are the data models sufficient? (Do all required fields exist, are types correct, is null safety handled?)
- Is the error mapping complete? (Is every possible server error code mapped to a UI message?)
- Are there any import cycles introduced by the plan?

### Dimension 3: Edge Case Coverage Check

For each edge case in Phase 3's inventory:

- Is there a specific code path in the Phase 2 plan that handles this edge case?
- If the edge case has no handler: is it intentionally deferred (with justification) or missed?
- Are High-risk edge cases handled at the correct layer (not just a UI toast over a crash)?
- Does the plan distinguish between "expected errors" (show to user) vs. "unexpected errors" (log + generic message)?
- Are concurrent/race condition edge cases handled with appropriate guards (isLoading flag, cancellation tokens, stream management)?

### Dimension 4: TODO Completeness Check

- Does the TODO list have at least one item for every file in the Phase 2 file plan?
- Is every acceptance criterion from Phase 1 covered by at least one `[VERIFY]` TODO?
- Is every `[IMPL]` TODO paired with at least one `[TEST]` TODO?
- Are there `[RARE]` scenario TODOs present? (If count = 0, this is a mandatory gap)
- Does every error type from the error mapping have its own `[IMPL]` TODO? (No "handle all errors" catch-alls)
- Is the "Uncovered Scenarios" table present and non-empty if any scenario was intentionally skipped?
- Are all TODO descriptions concrete? (Flag any containing "适当地", "合理地", "根据情况", "appropriately", "as needed")
- Is the TODO ordering dependency-correct? (No TODO depends on a later-numbered TODO)

---

## Validation Verdict Schema

```markdown
## Phase 4: Plan Validation

### Dimension 1: Completeness

| Check | Status | Finding |
|---|---|---|
| All requirement points addressed | ✅ PASS | |
| All acceptance criteria traceable | ⚠️ GAP | AC-03 "error shown without crash" has no explicit error boundary in LoginPage |
| All integration points included | ✅ PASS | |
| Error handling at all layers | ❌ MISSING | Data layer has no error handling for malformed JSON response |
| DI registration included | ✅ PASS | |

**Completeness gaps found: 2**

### Dimension 2: Accuracy

| Check | Status | Finding |
|---|---|---|
| Class names match conventions | ✅ PASS | |
| Interface contracts correct | ✅ PASS | AuthRepositoryImpl satisfies AuthRepository interface |
| Dependency direction correct | ✅ PASS | |
| Provider scopes correct | ⚠️ WARNING | AuthNotifier scoped globally but should be autoDispose |
| Routing handles all states | ✅ PASS | |
| Data models sufficient | ✅ PASS | |
| Error mapping complete | ❌ MISSING | HTTP 409 (conflict) not mapped |
| No import cycles | ✅ PASS | |

**Accuracy issues found: 2**

### Dimension 3: Edge Case Coverage

| EC ID | Scenario | Covered in Plan? | Handler Location |
|---|---|---|---|
| EC-01 | Empty email | ✅ YES | LoginPage form validator |
| EC-02 | Short password | ✅ YES | LoginPage form validator |
| EC-03 | Network timeout | ✅ YES | AuthRepositoryImpl DioException catch |
| EC-04 | HTTP 401 | ✅ YES | Error mapping in repository |
| EC-05 | HTTP 500 | ✅ YES | Generic error fallback |
| EC-06 | Double-tap submit | ❌ NOT COVERED | No isLoading guard in plan |
| EC-07 | Navigate away mid-request | ⚠️ PARTIAL | autoDispose handles cleanup but cancellation not explicit |
| EC-08 | Already authenticated | ✅ YES | go_router redirect |

**Uncovered edge cases: 1 (EC-06) | Partial: 1 (EC-07)**

### Dimension 4: TODO Completeness

| Check | Status | Finding |
|---|---|---|
| Every file in plan has ≥1 TODO | ✅ PASS | |
| Every AC has a [VERIFY] TODO | ⚠️ GAP | AC-03 has no [VERIFY] TODO |
| Every [IMPL] has a [TEST] TODO | ❌ MISSING | TODO-021 (router redirect) has no test |
| [RARE] scenario TODOs present | ✅ PASS | 8 [RARE] TODOs |
| Each error type is separate TODO | ✅ PASS | 401/500/timeout each have own TODO |
| Uncovered scenarios table present | ✅ PASS | 2 scenarios documented |
| No vague TODO descriptions | ✅ PASS | |
| Dependency order correct | ✅ PASS | |

**TODO gaps: 2**

### Validation Summary

| Dimension | Issues Found | Severity |
|---|---|---|
| Completeness | 2 gaps | Medium |
| Accuracy | 2 issues | Medium |
| Edge Case Coverage | 1 uncovered, 1 partial | Medium |
| TODO Completeness | 2 gaps | Medium |

### Required Plan Amendments Before Phase 5

1. **Add isLoading guard in AuthNotifier** to prevent double-submit (covers EC-06)
2. **Add JSON parse error handling** in AuthRepositoryImpl (completeness gap)
3. **Add HTTP 409 mapping** to error mapper (accuracy issue)
4. **Change AuthNotifier to .autoDispose** (accuracy issue)
5. **Add error boundary / try-catch in LoginPage** for unexpected widget errors (AC-03 gap)
6. **Add [VERIFY] TODO for AC-03** (TODO gap)
7. **Add [TEST] TODO for TODO-021** (router redirect test missing)

> Note: These amendments are logged but do not require re-running Phase 2 in full.
> They are targeted additions. Phase 5 tests will cover all of them.
```

---

## Validation Rules

- Every ❌ MISSING item is a **blocker** — must be resolved (either fix the plan or explicitly accept the gap with justification)
- Every ⚠️ WARNING or PARTIAL item is a **non-blocker** — should be addressed but plan can proceed
- If total blockers ≥ 3 → recommend a full Phase 2 re-plan rather than patching
- The validation verdict feeds directly into Phase 6 scoring (Completeness + Accuracy + Edge Case dimensions)
