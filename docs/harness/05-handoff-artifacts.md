---
description: Handoff artifact rules. Defines the exact schema for handoff.md and progress.json. Governs context continuity between agent sessions.
globs: ["handoff.md", "progress.json"]
alwaysApply: true
---

# Handoff Artifacts

## Why Handoff Matters

Each agent session has a fresh context window. Without `handoff.md`, the next agent has no memory of:
- What was implemented
- What was deferred
- What files are in what state
- What errors were encountered

**`handoff.md` is the agent's memory.**

---

## handoff.md Schema

Every session must produce a `handoff.md` that follows this exact structure:

```markdown
# Harness Handoff

## Session Metadata
- **Date:** <ISO8601>
- **Feature completed:** <F00X_layer_description>
- **Next feature:** <F00Y_layer_description>
- **Session number:** <N>
- **Attempts this feature:** <N>

---

## What Was Done

### Files Created
- `lib/features/auth/presentation/pages/login_page.dart` — LoginPage with form validation
- `lib/features/auth/domain/usecases/login_usecase.dart` — LoginUsecase returning Either
- `test/features/auth/data/auth_repository_test.dart` — 3 unit tests

### Files Modified
- `lib/core/router/app_router.dart` — added /login and /home routes
- `pubspec.yaml` — added go_router 13.x

### Key Design Decisions
- Used Riverpod AsyncNotifier over StateNotifier for login flow (supports loading state natively)
- Deferred SecureStorage to F007 to keep this feature focused on UI + logic

---

## State for Next Agent

### Entry Point
> Next agent should start by reading `lib/core/router/app_router.dart` and
> `lib/features/auth/presentation/providers/auth_provider.dart` to understand
> current auth state shape before implementing HomeScreen.

### Assumptions Next Agent Can Rely On
- `AuthState` is sealed with: initial | loading | authenticated(User) | error(String)
- `AuthNotifier` is live at `authStateProvider`
- JWT token is in memory (not persisted yet — see deferred work)
- `/home` route exists but HomeScreen is a placeholder

### Things Next Agent Must NOT Change
- `AuthNotifier` interface — HomeScreen depends on it
- Route paths `/auth/login` and `/home` — deep links being set up

---

## Deferred Work

| Item | Deferred To | Reason |
|---|---|---|
| SecureStorage for JWT | F007_infra_secure_storage | Separate infra concern |
| Logout button logic | F005_presentation_home_screen | Belongs in HomeScreen |
| Biometric login | F010_presentation_biometric_auth | Out of scope for MVP |

---

## Known Issues

| Issue | Severity | File | Description |
|---|---|---|---|
| Token not persisted | LOW | auth_provider.dart | In-memory only, resets on app restart |
| Email validator is naive | LOW | login_page.dart | Only checks @ symbol |

---

## Failed Check Output (if applicable)

```
[Leave empty if checks passed. Paste exact output if not.]
```

---

## Environment Snapshot
- Flutter: 3.19.2
- Dart: 3.3.0
- Packages added this session: go_router 13.2.0
- Build target tested: Android debug APK
- All checks: ✅ PASSING

---

## Blockers for Next Session

[None] OR [describe blocker]
```

---

## progress.json Full Schema

```json
{
  "project": "MyApp",
  "spec_version": "1.0",
  "created_at": "2024-03-10T09:00:00Z",
  "last_updated": "2024-03-15T14:30:00Z",
  "flutter_version": "3.19.2",
  "state_management": "riverpod",
  "navigation": "go_router",
  "session_count": 4,
  "current_feature": "F005_presentation_home_screen",
  "features": [
    {
      "id": "F001_infra_project_structure",
      "description": "Scaffold folder structure, pubspec, base theme, router skeleton",
      "status": "completed",
      "depends_on": [],
      "files_affected": [
        "pubspec.yaml",
        "lib/main.dart",
        "lib/core/theme/app_theme.dart",
        "lib/core/router/app_router.dart"
      ],
      "acceptance_criteria": [
        "flutter pub get succeeds",
        "App launches on Android",
        "AppTheme applied globally"
      ],
      "attempts": 1,
      "last_error": null,
      "completed_at": "2024-03-11T10:00:00Z"
    },
    {
      "id": "F004_presentation_login_screen",
      "description": "LoginPage UI, AuthNotifier, LoginUsecase, AuthRepository",
      "status": "completed",
      "depends_on": ["F002_data_user_model", "F003_domain_auth_entities"],
      "files_affected": [
        "lib/features/auth/presentation/pages/login_page.dart",
        "lib/features/auth/presentation/providers/auth_provider.dart",
        "lib/features/auth/domain/usecases/login_usecase.dart",
        "lib/features/auth/data/repositories/auth_repository_impl.dart",
        "test/features/auth/data/auth_repository_test.dart"
      ],
      "acceptance_criteria": [
        "Login form validates email and password",
        "Successful login navigates to /home",
        "Failed login shows error snackbar",
        "Loading state shows CircularProgressIndicator"
      ],
      "attempts": 1,
      "last_error": null,
      "completed_at": "2024-03-15T14:30:00Z"
    },
    {
      "id": "F005_presentation_home_screen",
      "description": "HomeScreen with user profile display and logout",
      "status": "pending",
      "depends_on": ["F004_presentation_login_screen"],
      "files_affected": [
        "lib/features/home/presentation/pages/home_page.dart",
        "lib/features/home/presentation/widgets/user_profile_header.dart",
        "test/features/home/presentation/home_page_test.dart"
      ],
      "acceptance_criteria": [
        "Displays logged-in user's name and email",
        "Logout button clears auth state and navigates to /auth/login",
        "Widget test covers both states"
      ],
      "attempts": 0,
      "last_error": null,
      "completed_at": null
    }
  ]
}
```

## Feature Status Values

| Status | Meaning |
|---|---|
| `pending` | Not started |
| `in_progress` | Currently being implemented (set at session start) |
| `blocked` | Cannot proceed, needs human decision |
| `completed` | Passed all checks |
| `skipped` | Intentionally deferred (with reason in description) |

## Handoff Anti-Patterns

❌ **Do NOT write vague handoffs:**
> "Implemented the auth stuff. Some things might need fixing."

✅ **Write precise handoffs:**
> "AuthNotifier.login() sets state to AuthState.loading() then either AuthState.authenticated(user) or AuthState.error(message). The User entity has id, email, displayName fields. Token is stored in memory via ref.read(tokenProvider.notifier).state = token."

❌ **Do NOT skip the deferred work section:**
> If you didn't implement something, document it. The next agent needs to know.

❌ **Do NOT omit file paths:**
> Always include the full relative path from project root.
