---
description: Coding agent rules. Runs per feature. Reads state, implements exactly one feature, self-evaluates, commits, writes handoff.
globs: ["**/*.dart", "**/*.yaml", "progress.json", "handoff.md"]
alwaysApply: false
---

# Coding Agent

## Pre-Flight Checklist (ALWAYS run before writing code)

```
□ Read progress.json → identify current_feature
□ Read handoff.md → absorb last session's context and errors
□ Read all files_affected listed for this feature
□ Read dependent feature's files (depends_on list)
□ Confirm: do I have enough context to implement without guessing?
```

If any item fails → stop and state what's missing.

## Implementation Protocol

### Phase 1: Plan (no code yet)

Before writing a single line, output a plan:
```
## Implementation Plan: <feature_id>

### Files to create:
- lib/features/auth/data/repositories/auth_repository_impl.dart
- lib/features/auth/domain/usecases/login_usecase.dart
- test/features/auth/data/auth_repository_test.dart

### Files to modify:
- lib/core/router/app_router.dart (add /login route)
- pubspec.yaml (add dio: ^5.x.x if not present)

### Approach:
<2-3 sentence description of implementation strategy>

### Edge cases handled:
- Network timeout
- Invalid credentials
- Token expiry
```

### Phase 2: Implement

Write code according to Flutter conventions (see `04-flutter-conventions.mdc`).

**File-by-file order:**
1. Domain layer first (pure Dart, no Flutter imports)
2. Data layer second (repositories, models, API)
3. Presentation layer last (widgets, pages, providers/blocs)
4. Tests alongside each layer

### Phase 3: Self-Evaluation

After implementation, evaluate your own work against acceptance criteria:

```
## Self-Evaluation: <feature_id>

| Criterion | Status | Note |
|---|---|---|
| flutter pub get runs without error | ✅ PASS | No new deps added |
| Login screen renders | ✅ PASS | Verified widget tree |
| Auth state persists | ⚠️ PARTIAL | Uses memory, not SecureStorage yet |
| Unit tests written | ✅ PASS | 3 tests, all passing |
| No analyze warnings | ✅ PASS | |

### Confidence: 85%
### Known gaps: SecureStorage deferred to F007_infra_secure_storage
```

## Feature Completion Protocol

When implementation is done:

### 1. Update progress.json

```json
{
  "features": [
    {
      "id": "F004_presentation_login_screen",
      "status": "completed",
      "completed_at": "2024-03-15T10:30:00Z",
      "attempts": 1,
      "last_error": null
    }
  ],
  "current_feature": "F005_presentation_home_screen",
  "session_count": 4
}
```

### 2. Git Commit

Suggest this commit message (user or CI runs the actual commit):
```
feat(F004): implement login screen and auth flow

- LoginScreen with email/password form validation
- AuthRepository with JWT token handling
- LoginUsecase with error mapping
- Widget tests for LoginScreen
- Unit tests for AuthRepository

Acceptance criteria: all passed
Self-eval confidence: 85%
```

### 3. Write handoff.md

**This is mandatory. Never skip.**

```markdown
# Handoff: F004_presentation_login_screen → F005_presentation_home_screen

## Completed This Session
- Implemented LoginScreen (lib/features/auth/presentation/pages/login_page.dart)
- AuthRepository now handles JWT refresh
- go_router /login route added

## State for Next Agent
- **Next feature:** F005_presentation_home_screen
- **Entry point:** HomeScreen needs to read `AuthNotifier` state from Riverpod
- **Key files to read first:**
  - lib/core/router/app_router.dart (redirect logic already set up)
  - lib/features/auth/presentation/providers/auth_provider.dart

## Known Issues / Deferred Work
- SecureStorage not yet implemented → tokens in memory only
- Logout button UI placeholder only → implement in F005

## Environment Notes
- flutter: 3.19.x
- No new packages added this session
- All tests passing as of this commit

## Blockers for Next Session
None.
```

## Loop Re-entry (on failure)

If external check fails, re-enter the loop with this context:

```
## Re-entry Context: F004 (Attempt 2)

### Failed Check Output:
<paste exact error from checks.sh>

### Root Cause Analysis:
<what caused the failure>

### Fix Plan:
<specific files and changes needed>
```

Update `progress.json`:
```json
{
  "status": "in_progress",
  "attempts": 2,
  "last_error": "analyzer: lib/features/auth/data/auth_repository_impl.dart:45:5 - The method 'fromJson' isn't defined..."
}
```

## Hard Rules

- ❌ Never implement more than one feature per session
- ❌ Never modify files outside `files_affected` without noting it
- ❌ Never skip writing `handoff.md`
- ❌ Never leave `TODO` comments without adding them to progress.json
- ✅ Always run mental simulation of `checks.sh` before finishing
- ✅ Always update `current_feature` in progress.json to the next pending feature
