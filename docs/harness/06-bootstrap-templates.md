---
description: Template files for SPEC.md and initial project artifacts. Use this to bootstrap a new Flutter harness project.
globs: ["SPEC.md"]
alwaysApply: false
---

# Bootstrap Templates

## SPEC.md Template (fill before running initializer)

```markdown
# App Specification

## App Overview
- **Name:** <AppName>
- **Tagline:** <one sentence>
- **Target platforms:** iOS / Android / Web / macOS (circle applicable)

## Core Features
<!-- List features in priority order -->
1. User authentication (email + password)
2. Home dashboard with <X>
3. <Feature 3>

## Screens
<!-- List all screens with brief description -->
| Screen | Route | Description |
|---|---|---|
| Splash | /splash | Brand screen, determines auth redirect |
| Login | /auth/login | Email/password form |
| Register | /auth/register | Sign-up flow |
| Home | /home | Main dashboard |

## Data Models
<!-- Describe key entities -->
### User
- id: String
- email: String
- displayName: String?
- createdAt: DateTime

## API / Backend
- Base URL: https://api.example.com/v1
- Auth: JWT Bearer token
- Key endpoints:
  - POST /auth/login → { token, user }
  - GET /users/me → User
  - ...

## State Management Choice
- [ ] Riverpod (recommended)
- [ ] Bloc/Cubit
- [ ] Provider

## Navigation Choice
- [ ] go_router (recommended)
- [ ] auto_route

## Non-Functional Requirements
- [ ] Offline support (SQLite / Hive)
- [ ] Biometric auth
- [ ] Dark mode
- [ ] Localisation (list languages)
- [ ] Analytics
- [ ] Push notifications

## Out of Scope (v1)
- <list explicitly to prevent scope creep>
```

---

## Initial progress.json Template

```json
{
  "project": "MyApp",
  "spec_version": "1.0",
  "created_at": "",
  "last_updated": "",
  "flutter_version": "3.19.x",
  "state_management": "riverpod",
  "navigation": "go_router",
  "session_count": 0,
  "current_feature": "F001_infra_project_structure",
  "features": []
}
```
*(Initializer agent will populate features array)*

---

## Initial handoff.md Template

```markdown
# Harness Handoff

## Session Metadata
- **Date:** —
- **Feature completed:** (initializer run)
- **Next feature:** F001_infra_project_structure
- **Session number:** 0
- **Attempts this feature:** 0

---

## What Was Done
- Project initialized by harness initializer
- progress.json created with feature list
- .harness/checks.sh created
- Folder structure scaffolded

---

## State for Next Agent

### Entry Point
Start by reading `SPEC.md` and `progress.json` to understand the project.
First feature to implement: **F001_infra_project_structure**

### Assumptions
- Flutter version confirmed: see pubspec.yaml
- State management: Riverpod
- Navigation: go_router

---

## Deferred Work
None at init.

---

## Known Issues
None at init.

---

## Environment Snapshot
- All checks: ✅ N/A (no code yet)
- Blockers: None
```

---

## .harness/checks.sh Template

```bash
#!/bin/bash
# Flutter Harness External Check Script
# Run after every coding agent session
set -e

FEATURE=${1:-"unknown"}
echo "================================================"
echo "Flutter Harness: External Check"
echo "Feature: $FEATURE"
echo "================================================"

echo ""
echo "[1/4] 📊 Static Analysis..."
flutter analyze --no-pub --fatal-infos
echo "✅ Analysis passed"

echo ""
echo "[2/4] 🎨 Formatting Check..."
dart format --set-exit-if-changed lib/ test/
echo "✅ Formatting passed"

echo ""
echo "[3/4] 🧪 Running Tests..."
flutter test --reporter=compact
echo "✅ Tests passed"

echo ""
echo "[4/4] 🔨 Build Smoke Test..."
flutter build apk --debug --no-pub 2>&1 | tail -5
echo "✅ Build passed"

echo ""
echo "================================================"
echo "✅ ALL CHECKS PASSED — Feature: $FEATURE"
echo "================================================"
```

---

## Recommended Cursor Workflow

When using these MDC rules with Cursor:

1. **To start a new project:**
   - Create `SPEC.md` using the template above
   - Open Cursor, type: `@initializer-agent Run the Flutter harness initializer for this project`

2. **To implement the next feature:**
   - Open Cursor, type: `@coding-agent Implement the next pending feature from progress.json`

3. **After coding agent finishes:**
   - Run: `bash .harness/checks.sh`
   - If PASS: commit and run coding agent again for next feature
   - If FAIL: paste error into Cursor and type: `@coding-agent Fix the failed check`

4. **To check overall progress:**
   - Ask: `Read progress.json and tell me what's done and what's left`
