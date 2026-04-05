# Phase 2: Technical Plan

## Role

Produce a concrete, file-level execution plan for the requirement.
This is the core deliverable. Everything else (edge cases, tests, scoring) validates this.

---

## Prompt Template (internal — agent thinks through this)

```
基于 Phase 1 收集的上下文，现在生成这个需求的技术执行方案。

我需要思考：
- 这个需求的架构层次（从哪一层开始，数据如何流动）
- 需要新建哪些文件，每个文件的职责是什么
- 需要修改哪些现有文件，改动的边界在哪里
- 各个组件之间的依赖关系和调用顺序
- 这个方案是否符合项目现有的架构风格
```

---

## Bullet-Point Prompt Details

### 1. Architecture Analysis

- Identify which architectural layers this requirement touches (e.g., presentation / domain / data)
- Trace the data flow from user action → UI state → domain logic → data source → response
- Identify the single "spine" of the implementation: the main execution path from trigger to result
- Flag any cross-cutting concerns (auth, logging, error handling, analytics)
- State which design patterns apply (Repository, Usecase, Command, Observer, etc.)

### 2. File-by-File Plan

For each file in the plan, specify:

- **File path** — exact relative path from project root
- **Action** — CREATE | MODIFY | DELETE
- **Responsibility** — one sentence: what this file does
- **Key classes/functions** — list the main symbols to be added or changed
- **Interfaces it implements or depends on** — to catch integration mismatches early
- **Estimated lines of change** — rough order of magnitude (S: <50, M: 50–200, L: 200+)

### 3. Implementation Sequence

- List files in the order they should be implemented (dependency-first)
- Domain entities → repositories (interfaces) → data sources → repository impl → usecases → providers/blocs → UI
- Mark any files that can be worked on in parallel (no dependency between them)
- Identify the "critical path" — the sequence that gates everything else

### 4. Integration Points

- List every place the new code integrates with existing code
- For each integration point: which existing symbol is called, from which new file
- Flag any integration points where the existing API may need to change (high risk)
- Note any dependency injection registrations needed (Riverpod providers, get_it bindings, etc.)

### 5. Technical Constraints & Decisions

- State any non-obvious technical decisions made (and why)
- Identify alternatives that were considered but rejected (brief rationale)
- Flag any technical debt this plan introduces and where it's acceptable
- Note any third-party packages required (with version constraints if relevant)

### 6. Risk Assessment

- List top 3 technical risks in this plan
- For each risk: likelihood (H/M/L) × impact (H/M/L) → priority
- Suggest a mitigation for each high-priority risk

---

## Output Schema

```markdown
## Phase 2: Technical Plan

### Architecture Overview
<2–3 sentence description of the approach and data flow>

### Data Flow
User action → [ComponentA] → [UsecaseB] → [RepositoryC] → [DataSourceD] → Response

### File Plan
| File | Action | Responsibility | Key Symbols | Size |
|---|---|---|---|---|
| lib/features/auth/domain/usecases/login_usecase.dart | CREATE | Orchestrates login, returns Either<Failure,User> | LoginUsecase, LoginParams | S |
| lib/features/auth/data/repositories/auth_repo_impl.dart | CREATE | Calls remote, maps DTOs | AuthRepositoryImpl | M |
| lib/features/auth/presentation/pages/login_page.dart | CREATE | Login UI with form validation | LoginPage, _LoginForm | M |
| lib/core/router/app_router.dart | MODIFY | Add /auth/login route + redirect logic | GoRouter config | S |

### Implementation Sequence
1. UserEntity (read-only, already exists)
2. Failure classes (read-only)
3. AuthRepository interface → CREATE
4. UserModel + AuthRemoteDataSource → CREATE
5. AuthRepositoryImpl → CREATE
6. LoginUsecase → CREATE
7. AuthNotifier (Riverpod) → CREATE
8. LoginPage → CREATE
9. AppRouter → MODIFY

### Integration Points
| New Symbol | Calls Into | Existing File |
|---|---|---|
| AuthRepositoryImpl | DioClient | lib/core/network/dio_client.dart |
| AuthNotifier | LoginUsecase | (new, registered via Riverpod) |
| AppRouter | AuthNotifier | lib/features/auth/presentation/providers/auth_provider.dart |

### Technical Decisions
- Used Riverpod AsyncNotifier over StateNotifier: native loading/error/data states
- Deferred token persistence to a later sprint: keeps this plan focused
- No Bloc: project already uses Riverpod, consistency over preference

### Risk Assessment
| Risk | Likelihood | Impact | Priority | Mitigation |
|---|---|---|---|---|
| DioClient API mismatch | M | H | High | Read DioClient source before implementing AuthRemoteDataSource |
| go_router redirect loop | L | H | Medium | Test auth guard with both authenticated and unauthenticated states |
| Riverpod circular dependency | L | M | Low | Register providers in correct order, use ref.read in callbacks only |
```

---

## Re-Plan Trigger (from Phase 6)

If Phase 6 scores this plan < 8/10, return here and:

- Re-read the failing dimension feedback from Phase 6
- Revise the specific section of the plan that caused the low score
- Re-run Phases 3 → 4 → 5 → 6 with the updated plan
- Do NOT start from Phase 1 again unless the entire approach is wrong
