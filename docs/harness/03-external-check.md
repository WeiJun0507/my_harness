---
description: External check gate rules. Defines what constitutes a pass/fail, how to interpret check output, and loop exit conditions.
globs: [".harness/checks.sh", "analysis_options.yaml"]
alwaysApply: false
---

# External Check Gate

## What "External Check" Means

This is the **only objective gate** in the loop. The agent's self-evaluation is subjective. The external check is ground truth.

External checks run **after** every coding session, before deciding Pass/Fail.

## Check Levels (in order)

### Level 1: Static Analysis (BLOCKING)
```bash
flutter analyze --no-pub --fatal-infos
```
- Any error → **FAIL**
- Any warning → **FAIL** (enforce strict)
- Info only → configurable (default: ignore)

### Level 2: Formatting (BLOCKING)
```bash
dart format --set-exit-if-changed lib/ test/
```
- Any unformatted file → **FAIL**
- Agent must always format before finishing

### Level 3: Unit Tests (BLOCKING)
```bash
flutter test --reporter=compact
```
- Any failing test → **FAIL**
- Zero tests written for a feature → **WARN** (not blocking, but logged)

### Level 4: Build Smoke Test (BLOCKING on first failure per feature)
```bash
flutter build apk --debug --no-pub 2>&1 | tail -20
```
- Build error → **FAIL**
- Acceptable to skip on pure domain/data features if build is expensive

## Pass Criteria

All 4 levels must exit with code 0.

```
✅ PASS = Exit loop → mark feature complete → advance to next feature
❌ FAIL = Re-enter loop → agent reads error → fix → re-check
```

## Failure Response Protocol

When a check fails, the **orchestrator** (or CI) must:

1. Capture full stderr output
2. Write to `handoff.md` under `## Failed Check Output`
3. Set `progress.json` feature status to `"in_progress"`
4. Increment `attempts` counter
5. Re-trigger coding agent with failure context

## Loop Exit Conditions

### Normal Exit
- All features in `progress.json` have `"status": "completed"`
- Final `checks.sh` passes clean

### Emergency Exit (escalate to user)
- Same feature fails **3 consecutive times**
- Feature `attempts >= 3` AND `status != "completed"`
- Agent must output:
  ```
  🚨 HARNESS ESCALATION: F00X failed 3 times
  Last error: <error summary>
  Recommended action: manual review of <file>
  ```

## analysis_options.yaml (Recommended)

```yaml
include: package:flutter_lints/flutter.yaml

analyzer:
  strong-mode:
    implicit-casts: false
    implicit-dynamic: false
  errors:
    missing_required_param: error
    missing_return: error
    dead_code: warning
    unused_import: warning
    unnecessary_null_comparison: warning

linter:
  rules:
    - always_declare_return_types
    - always_use_package_imports
    - avoid_print
    - avoid_unnecessary_containers
    - prefer_const_constructors
    - prefer_const_declarations
    - prefer_final_fields
    - prefer_final_locals
    - sized_box_for_whitespace
    - use_key_in_widget_constructors
```

## CI Integration (Optional)

If using GitHub Actions:

```yaml
# .github/workflows/harness-check.yml
name: Harness Check

on:
  push:
    branches: [main, 'feature/**']

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.19.x'
      - run: flutter pub get
      - run: bash .harness/checks.sh
```

## Check Output Interpretation Guide

| Error Pattern | Layer | Likely Cause |
|---|---|---|
| `The method 'X' isn't defined` | Any | Missing import or wrong class |
| `A value of type 'X' can't be assigned to 'Y'` | Data/Domain | Model mismatch, null safety issue |
| `The named parameter 'X' isn't defined` | Presentation | Widget API changed |
| `Undefined name 'X'` | Any | Missing import or barrel export |
| `Dead code` | Any | Unreachable branch, check logic |
| `Build failed: Gradle` | Infra | Android config issue |
| `No tests were found` | Test | Test file naming or location wrong |
