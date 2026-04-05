# Phase 6: Scoring Summary

## Role

Produce an honest, multi-dimensional score for the complete plan.
If the overall score is < 8/10, identify which dimensions are failing
and trigger a Phase 2 re-plan for those specific dimensions.

---

## Prompt Template (internal — agent thinks through this)

```
现在我需要对这份完整的执行计划进行评分。

评分必须诚实——不能为了避免重新规划而虚高分数。

我会从 5 个维度评分（每个维度 0–10 分），
然后计算加权总分。
如果加权总分 < 8，我需要明确指出哪些维度失败，
并且触发针对性的计划修改。
```

---

## Bullet-Point Prompt Details

### Dimension 1: Completeness (完整性) — Weight: 25%

Evaluate:

- Does the plan cover 100% of the stated requirement points?
- Are all acceptance criteria from Phase 1 traceable to implementation?
- Are all edge cases from Phase 3 either handled or explicitly deferred with reason?
- Are all integration points (DI, routing, error handling) included?
- Are there any missing files that are implied by the plan but not listed?
- **TODO coverage:** Does the TODO list have items for every scenario type (NORMAL / EDGE / RARE)?
- **TODO coverage:** Is the `[RARE]` count > 0? (Zero rare TODOs is always a gap)
- **TODO coverage:** Does every `[IMPL]` TODO have a paired `[TEST]` TODO?
- **TODO coverage:** Is the "Uncovered Scenarios" table present and honest?

Score guide:

- 10: Zero gaps. Every requirement point, AC, and integration point is addressed.
- 8–9: 1–2 minor gaps, all explicitly noted and not blocking.
- 6–7: Multiple gaps, at least one blocking (missing error handling, unaddressed AC).
- ≤5: Significant portions of the requirement are not addressed.

### Dimension 2: Accuracy (准确性) — Weight: 25%

Evaluate:

- Are the class names, method signatures, and interfaces consistent with project conventions?
- Is the dependency direction architecturally correct?
- Are the provider scopes, lifecycle, and disposal correct?
- Are data models correct (types, nullability, serialization)?
- Are error types correctly modeled and mapped?
- Would this plan compile and run without modification?

Score guide:

- 10: Plan is immediately implementable as-is. No corrections needed.
- 8–9: 1–2 minor inaccuracies (wrong scope, naming inconsistency) — easily fixed.
- 6–7: Multiple inaccuracies, at least one requiring non-trivial correction.
- ≤5: Fundamental accuracy issues (wrong architecture direction, broken interfaces).

### Dimension 3: Professionalism (专业性) — Weight: 20%

Evaluate:

- Is the plan structured clearly enough for another developer to follow without asking questions?
- Are technical decisions explained (not just stated)?
- Are risks identified and mitigated, not just listed?
- Is the language precise (no ambiguous terms like "handle it" or "deal with errors")?
- Does the plan reflect awareness of the full stack (not just the happy path UI)?
- Are test cases concrete enough to be written directly from the plan?

Score guide:

- 10: A senior engineer would approve this plan immediately without questions.
- 8–9: A few clarifications needed but overall immediately actionable.
- 6–7: Significant ambiguity — developer would need to make too many decisions not in the plan.
- ≤5: Plan is too vague to be followed reliably.

### Dimension 4: Extensibility (可拓展性) — Weight: 15%

Evaluate:

- Does the plan introduce abstractions that allow future features to be added without modifying existing code?
- Are the interfaces defined narrowly enough to be substitutable?
- Is there unnecessary tight coupling that would make future changes expensive?
- Does the plan follow the Open/Closed principle where appropriate?
- Are deferred features clearly separated and non-blocking?
- Would adding a new feature in the same domain require changing the core of this plan?

Score guide:

- 10: New features in this domain can be added by implementing an interface, not modifying existing code.
- 8–9: Minor coupling exists but clearly documented and intentional.
- 6–7: Multiple tight couplings that would cause friction on future features.
- ≤5: Plan creates a design that locks in the current approach and resists change.

### Dimension 5: Technical Analysis Depth (技术方案分析) — Weight: 15%

Evaluate:

- Were alternatives considered and the best approach chosen with reasoning?
- Are the technical constraints and tradeoffs clearly articulated?
- Are the risks realistic and prioritized (not just a generic risk list)?
- Does the plan demonstrate awareness of performance, security, and scalability?
- Is the implementation sequence optimal (dependency-first, parallel where safe)?
- Does the test coverage strategy reflect understanding of what can actually fail?

Score guide:

- 10: Plan shows deep engineering judgment. Alternatives considered. Tradeoffs explicit.
- 8–9: Good analysis with 1–2 missed considerations.
- 6–7: Surface-level analysis. Alternatives not considered. Risks generic.
- ≤5: No meaningful technical analysis beyond "we'll use X framework."

---

## Scoring Computation

```
Weighted Score = (D1 × 0.25) + (D2 × 0.25) + (D3 × 0.20) + (D4 × 0.15) + (D5 × 0.15)
```

---

## Output Schema

```markdown
## Phase 6: Scoring Summary

### Score Card

| Dimension | Weight | Raw Score | Weighted Score | Status |
|---|---|---|---|---|
| Completeness | 25% | 8/10 | 2.00 | ✅ |
| Accuracy | 25% | 9/10 | 2.25 | ✅ |
| Professionalism | 20% | 7/10 | 1.40 | ⚠️ |
| Extensibility | 15% | 8/10 | 1.20 | ✅ |
| Technical Analysis | 15% | 6/10 | 0.90 | ⚠️ |

**Weighted Total: 7.75 / 10**
**Verdict: ❌ BELOW THRESHOLD (< 8.0) — Re-plan required**

---

### Dimension Feedback

#### Completeness (8/10) ✅
**Strengths:**
- All 4 acceptance criteria traceable to implementation files
- All integration points explicitly listed
- Edge case deferred list clearly documented

**Gaps:**
- JSON parse error handling was not in the original plan (added in Phase 4 amendments)
- HTTP 409 error mapping was missing (added in Phase 4 amendments)

#### Accuracy (9/10) ✅
**Strengths:**
- Dependency direction is correct throughout
- Interface contracts are properly defined

**Issues:**
- AuthNotifier should be `.autoDispose` — minor correction needed

#### Professionalism (7/10) ⚠️
**Strengths:**
- File plan table is clear and complete
- Implementation sequence is well-ordered

**Weaknesses:**
- Technical decisions section uses vague language ("handle errors appropriately")
- Risk mitigations are stated but not specific enough to act on
- The "Professionalism" gap is pulling the overall score below 8

#### Extensibility (8/10) ✅
**Strengths:**
- AuthRepository interface allows future auth providers (OAuth, biometric) to be added
- Usecase pattern isolates business logic from both UI and data sources

**Potential issues:**
- AuthNotifier is global — feature-scoped auth state not possible without refactor

#### Technical Analysis (6/10) ⚠️
**Weaknesses:**
- No discussion of whether JWT should be in memory vs. SecureStorage in this sprint
- Alternative state management approach (Bloc) not considered with rationale
- Performance concern: loading all auth state globally even on non-auth screens — not addressed

---

### Re-Plan Directive

**Score 7.75 < 8.0 — Plan must be revised.**

**Dimensions failing threshold (< 8.0):**
1. Professionalism (7/10) — revise Phase 2 technical decisions section
2. Technical Analysis (6/10) — add alternatives analysis and performance consideration

**Targeted revisions required (do NOT re-do full Phase 2):**
1. Replace vague language in "Technical Decisions" with specific, actionable statements
2. Add: token storage decision (why memory is acceptable for this sprint)
3. Add: Bloc alternative considered and rejected (reason: project already uses Riverpod)
4. Add: auth state performance note (global state is acceptable, lazy initialization used)

**After revisions:** Re-run Phase 4 → Phase 5 (verify no changes needed) → Phase 6.
Expected score after revision: 8.5–9.0.
```

---

## Re-Plan Rules

- If score ≥ 8.0 → ✅ Deliver the plan. No re-plan.
- If score 7.0–7.9 → Targeted revision of failing dimensions only. Re-run Phase 4 → 5 → 6.
- If score 5.0–6.9 → Major revision of Phase 2 required. Re-run Phase 2 → 3 → 4 → 5 → 6.
- If score < 5.0 → Fundamental direction is wrong. Restart from Phase 1 with user.

**Never inflate scores to avoid re-planning.**
A re-plan that produces a score of 8.5 is more valuable than a delivered plan scored at a dishonest 8.0.

---

## Final Delivery (score ≥ 8.0)

When the score passes, output a clean final summary:

```markdown
## ✅ Execution Plan — Final Delivery

**Project:** <name>
**Requirement:** <one sentence summary>
**Plan Score:** <X.X> / 10
**Phases completed:** 6/6 | Re-plans: <n>

### Quick Reference
- Files to create: <n>
- Files to modify: <n>
- Unit tests: <n>
- Widget tests: <n>
- Edge cases covered: <n>/<total>

### Deliverables
1. [Phase 2] Technical Plan — file plan + implementation sequence
2. [Phase 3] Edge Case Inventory — <n> cases
3. [Phase 5] Test Suite — <n> tests targeting 100% coverage
4. [Phase 6] Score Card — <X.X>/10

Ready to implement. Begin with: <first file in implementation sequence>
```
