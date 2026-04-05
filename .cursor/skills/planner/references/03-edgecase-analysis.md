# Phase 3: Edge Case Analysis

## Role

Systematically identify boundary conditions and failure scenarios that the
Phase 2 plan must handle. This phase does not modify the plan — it produces
an edge case inventory that Phase 4 validates against and Phase 5 converts
to tests.

---

## Prompt Template (internal — agent thinks through this)

```
现在我需要系统性地思考这个需求的边缘情况。

我会从以下几个维度逐一分析：
- 输入边界：极端值、空值、格式异常
- 状态边界：并发、竞态条件、中间状态
- 网络/IO 边界：超时、失败、重试
- 权限/安全边界：未授权访问、数据越权
- 业务规则边界：约束冲突、状态机边界
- 用户行为边界：快速操作、意外操作、误操作
- 集成边界：依赖服务故障、API 变更、版本兼容
```

---

## Bullet-Point Prompt Details

### 1. Input Boundary Cases

- What happens when required fields are empty or null?
- What happens when string inputs exceed maximum length?
- What happens with special characters, Unicode, emoji in text fields?
- What happens with numeric inputs at min, max, and overflow values?
- What happens when an expected enum value is missing or unknown?
- What happens when a required object is null vs. missing vs. empty collection?

### 2. State Boundary Cases

- What happens if the user triggers this action twice rapidly (double-tap, double-submit)?
- What happens if the user navigates away while an async operation is in flight?
- What happens if the app is backgrounded and then foregrounded mid-operation?
- What happens if a dependent state (auth token, user session) expires mid-operation?
- What is the correct behavior when transitioning from state A → B fails halfway?

### 3. Network / IO Boundary Cases

- What happens on network timeout?
- What happens on HTTP 4xx errors (400 bad request, 401 unauthorized, 403 forbidden, 404 not found, 409 conflict)?
- What happens on HTTP 5xx server errors?
- What happens when the response body is malformed or missing expected fields?
- What happens when the device goes offline mid-request?
- Is retry logic needed? If yes: max retries, backoff strategy, idempotency?

### 4. Permission / Security Boundary Cases

- Can this feature be accessed without authentication? What should happen if attempted?
- Can a user access another user's data through this feature (IDOR risk)?
- Are there role-based access restrictions on any data returned or action performed?
- Is any sensitive data (PII, tokens) accidentally logged or surfaced in error messages?

### 5. Business Rule Boundary Cases

- What are the explicit constraints in the requirement (minimum/maximum, allowed states)?
- What are the implicit business rules (inferred from domain logic)?
- What happens when two valid business rules conflict with each other?
- What is the state machine boundary — which transitions are valid, which are invalid?

### 6. User Behavior Boundary Cases

- What happens if the user submits before all async dependencies are loaded?
- What happens if the user uses browser/OS back navigation at a critical moment?
- What happens if the user floods the feature with rapid repeated actions?
- What happens on first-time use (no prior data, empty state)?
- What happens after the feature is used once (existing data, update scenario)?

### 7. Integration Boundary Cases

- What if the downstream service (API, database, third-party SDK) is unavailable?
- What if the API contract changes (new required field, deprecated field removed)?
- What if a dependent local feature (local storage, keychain, file system) fails?
- What if the package/SDK version has a known bug that affects this feature?

---

## Output Schema

```markdown
## Phase 3: Edge Case Analysis

### Edge Case Inventory

| ID | Category | Scenario | Expected Behavior | Risk Level |
|---|---|---|---|---|
| EC-01 | Input | Email field submitted empty | Show "Email is required" validation error, no network call | High |
| EC-02 | Input | Password < 6 characters | Show "Password too short" error, no network call | High |
| EC-03 | Network | Network timeout during login | Show "Connection timeout, please retry" error. No crash. | High |
| EC-04 | Network | HTTP 401 from server | Show "Invalid credentials" error. Do not expose server message. | High |
| EC-05 | Network | HTTP 500 from server | Show generic "Something went wrong" error. Log internally. | High |
| EC-06 | State | User double-taps submit | Second tap ignored. Only one network request in flight at a time. | Medium |
| EC-07 | State | User leaves screen while login is loading | Cancel in-flight request. No navigation to /home after user has left. | Medium |
| EC-08 | Business | User already authenticated navigates to /login | Redirect to /home. Do not show login screen to authenticated user. | High |
| EC-09 | Security | Intercepted token replayed on different session | Token validation on server side. Client cannot mitigate, but must not expose token in logs. | Low (server-side) |
| EC-10 | User behavior | First-time user (no saved state) | Show empty form, no pre-fill, no error states on first render. | Low |

### Edge Cases from User's Input (carry-forward)
<List any edge cases the user explicitly mentioned, re-stated clearly>

### Edge Cases Not Covered By This Plan (deferred)
| ID | Scenario | Deferred To | Reason |
|---|---|---|---|
| EC-D1 | Biometric auth fallback | Future sprint | Out of scope per contract |
```

---

## Edge Case Quality Check

Before finishing Phase 3, verify:

- [ ] At least one edge case per category (7 categories above)
- [ ] Every High-risk edge case has a clear Expected Behavior
- [ ] At least one edge case directly tests each acceptance criterion from Phase 1
- [ ] No duplicate edge cases (same scenario described twice with different IDs)
- [ ] Deferred cases are explicitly noted, not silently dropped
