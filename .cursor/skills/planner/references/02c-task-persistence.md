# Phase 2c: Task Persistence & Execution Store

## Role

After the TODO checklist is generated in Phase 2b, serialize every TODO item
into a structured JSON task store. This becomes the single source of truth for
execution. The agent (or developer) pulls tasks one at a time, executes them,
and updates their status — exactly like a job queue.

---

## Why a Persistent Task Store

- TODO lists are human-readable but not machine-executable
- A task store gives every item a unique key, sequence order, and status
- Execution can be paused and resumed — agent picks up where it left off
- Progress is always visible (`status` field)
- Failed tasks can be retried without re-running the full plan

---

## Task Schema (per item)

Mirrors the structure in the image: `task_key`, `sequence_order`, `task_type`, `query`, `status`

```json
{
  "id": 1,
  "job_id": "<plan_id>",
  "task_key": "t1_create_auth_repository_interface",
  "sequence_order": 1,
  "task_type": "impl",
  "query": "Create lib/features/auth/domain/repositories/auth_repository.dart. Declare abstract class AuthRepository with method: Future<Either<Failure,User>> login(LoginParams params). No implementation — interface only.",
  "status": "pending",
  "scenario_type": "normal",
  "todo_ref": "TODO-001",
  "ec_ref": null,
  "file_path": "lib/features/auth/domain/repositories/auth_repository.dart",
  "depends_on": [],
  "acceptance": "File exists. AuthRepository is abstract. login() method signature matches exactly.",
  "completed_at": null,
  "error": null
}
```

---

## Field Definitions

| Field | Type | Description |
|---|---|---|
| `id` | int | Auto-increment. Global unique across all tasks in this plan. |
| `job_id` | string | Plan identifier. Format: `<project>_<feature>_<YYYYMMDD>`. Links all tasks to one plan run. |
| `task_key` | string | Snake_case. Format: `t{N}_{verb}_{object}`. Human-readable unique key. |
| `sequence_order` | int | Execution order. Tasks with same order can run in parallel. |
| `task_type` | string | `impl` \| `verify` \| `test` \| `infra` \| `ai_integration` |
| `query` | string | The exact instruction to execute. Specific enough to act on without any context. |
| `status` | string | `pending` \| `in_progress` \| `complete` \| `failed` \| `skipped` |
| `scenario_type` | string | `normal` \| `edge` \| `rare` |
| `todo_ref` | string | The `TODO-XXX` ID this was generated from (Phase 2b traceability) |
| `ec_ref` | string \| null | Edge case ID (`EC-XX`) this covers, or null |
| `file_path` | string \| null | Primary file this task touches. Null for verify/test tasks. |
| `depends_on` | int[] | `id`s of tasks that must be `complete` before this can start |
| `acceptance` | string | One-sentence definition of done. How to verify this task is complete. |
| `completed_at` | string \| null | ISO8601 timestamp when status set to `complete` |
| `error` | string \| null | Error message if status is `failed` |

---

## task_type Values

| Type | When to Use |
|---|---|
| `impl` | Writing new code — creating or modifying a Dart file |
| `verify` | Manually running the app and confirming a behavior |
| `test` | Writing a test file (unit, widget, or acceptance) |
| `infra` | Config changes — pubspec.yaml, analysis_options, router setup |
| `ai_integration` | Wiring the in-app Claude agent (tool definitions, AgentService) |

---

## Full JSON Output Format

The complete task store is output as `tasks.json` at the project root.

```json
{
  "plan_id": "auth_login_flow_20240310",
  "project": "MyApp",
  "feature": "Login Screen & Auth Flow",
  "created_at": "2024-03-10T09:00:00Z",
  "spec_version": "1.0",
  "total_tasks": 34,
  "completed_tasks": 0,
  "stats": {
    "impl": 21,
    "verify": 5,
    "test": 8,
    "infra": 0,
    "ai_integration": 0,
    "normal": 12,
    "edge": 14,
    "rare": 8
  },
  "tasks": [
    {
      "id": 1,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t1_create_auth_repository_interface",
      "sequence_order": 1,
      "task_type": "impl",
      "query": "Create lib/features/auth/domain/repositories/auth_repository.dart. Declare abstract class AuthRepository with one method: Future<Either<Failure,User>> login(LoginParams params). Import fpdart for Either. Import Failure from lib/core/errors/failure.dart. Import User from lib/features/auth/domain/entities/user.dart. No implementation body.",
      "status": "pending",
      "scenario_type": "normal",
      "todo_ref": "TODO-001",
      "ec_ref": null,
      "file_path": "lib/features/auth/domain/repositories/auth_repository.dart",
      "depends_on": [],
      "acceptance": "File exists. AuthRepository is abstract. login() signature is exactly: Future<Either<Failure,User>> login(LoginParams params).",
      "completed_at": null,
      "error": null
    },
    {
      "id": 2,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t2_create_user_model",
      "sequence_order": 2,
      "task_type": "impl",
      "query": "Create lib/features/auth/data/models/user_model.dart. Use freezed + json_serializable. Fields: id (String, required), email (String, required), displayName (String?, optional). Add toEntity() method returning User(id: id, email: email, displayName: displayName). Run build_runner after.",
      "status": "pending",
      "scenario_type": "normal",
      "todo_ref": "TODO-002",
      "ec_ref": null,
      "file_path": "lib/features/auth/data/models/user_model.dart",
      "depends_on": [1],
      "acceptance": "UserModel.fromJson(validJson) returns correct fields. toEntity() returns User instance. dart build_runner exits 0.",
      "completed_at": null,
      "error": null
    },
    {
      "id": 3,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t3_handle_missing_display_name",
      "sequence_order": 2,
      "task_type": "impl",
      "query": "In lib/features/auth/data/models/user_model.dart, ensure displayName field is annotated @Default(null) so fromJson does not throw when 'displayName' key is absent from the JSON map. Verify this is handled at the freezed annotation level, not with a try-catch.",
      "status": "pending",
      "scenario_type": "edge",
      "todo_ref": "TODO-003",
      "ec_ref": null,
      "file_path": "lib/features/auth/data/models/user_model.dart",
      "depends_on": [2],
      "acceptance": "UserModel.fromJson({'id':'1','email':'a@b.com'}) — no displayName key — does not throw. displayName is null.",
      "completed_at": null,
      "error": null
    },
    {
      "id": 14,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t14_add_loading_guard",
      "sequence_order": 7,
      "task_type": "impl",
      "query": "In lib/features/auth/presentation/providers/auth_provider.dart, inside AuthNotifier.login(), add an isLoading guard at the start of the method: if (state is AuthLoading) return; This prevents a second network request if login() is called while one is already in flight.",
      "status": "pending",
      "scenario_type": "edge",
      "todo_ref": "TODO-014",
      "ec_ref": "EC-06",
      "file_path": "lib/features/auth/presentation/providers/auth_provider.dart",
      "depends_on": [12],
      "acceptance": "Calling AuthNotifier.login() twice in rapid succession triggers exactly one Dio POST request. Verified via mock call count.",
      "completed_at": null,
      "error": null
    },
    {
      "id": 22,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t22_verify_auto_redirect_unauthenticated",
      "sequence_order": 11,
      "task_type": "verify",
      "query": "Launch the app on a device or simulator in an unauthenticated state (clear app data if needed). Confirm the app automatically navigates to /auth/login without showing any other screen. Confirm there are no console errors or red screen exceptions.",
      "status": "pending",
      "scenario_type": "normal",
      "todo_ref": "TODO-022",
      "ec_ref": null,
      "file_path": null,
      "depends_on": [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21],
      "acceptance": "App opens to /auth/login. No exceptions in debug console.",
      "completed_at": null,
      "error": null
    },
    {
      "id": 27,
      "job_id": "auth_login_flow_20240310",
      "task_key": "t27_unit_test_login_usecase_success",
      "sequence_order": 12,
      "task_type": "test",
      "query": "In test/features/auth/domain/login_usecase_test.dart, write a test: 'returns Right(User) on valid credentials'. Mock AuthRepository using mocktail. Stub repo.login(tParams) to return Right(tUser). Call usecase.call(tParams). Assert result == Right(tUser). Assert verify(()=>repo.login(tParams)).called(1).",
      "status": "pending",
      "scenario_type": "normal",
      "todo_ref": "TODO-027",
      "ec_ref": null,
      "file_path": "test/features/auth/domain/login_usecase_test.dart",
      "depends_on": [10],
      "acceptance": "flutter test test/features/auth/domain/login_usecase_test.dart exits 0. Test name appears in output.",
      "completed_at": null,
      "error": null
    }
  ]
}
```

---

## Execution Protocol (how to consume tasks.json)

### Step 1: Get next executable task

```python
def get_next_task(tasks: list[dict]) -> dict | None:
    """
    Returns the next task that:
    - Has status == 'pending'
    - All depends_on tasks have status == 'complete'
    Sorted by sequence_order ascending.
    """
    complete_ids = {t["id"] for t in tasks if t["status"] == "complete"}
    candidates = [
        t for t in tasks
        if t["status"] == "pending"
        and all(dep in complete_ids for dep in t["depends_on"])
    ]
    return min(candidates, key=lambda t: t["sequence_order"]) if candidates else None
```

### Step 2: Mark task in_progress before executing

```python
def start_task(tasks: list[dict], task_id: int) -> None:
    task = next(t for t in tasks if t["id"] == task_id)
    task["status"] = "in_progress"
    save_tasks(tasks)  # persist immediately
```

### Step 3: Execute using query field

The `query` field is the exact instruction. Pass it directly to the agent:

```python
task = get_next_task(tasks)
start_task(tasks, task["id"])

# The query IS the prompt — no additional context needed
result = agent.execute(task["query"])
```

### Step 4: Mark complete or failed

```python
from datetime import datetime, timezone

def complete_task(tasks: list[dict], task_id: int) -> None:
    task = next(t for t in tasks if t["id"] == task_id)
    task["status"] = "complete"
    task["completed_at"] = datetime.now(timezone.utc).isoformat()
    save_tasks(tasks)

def fail_task(tasks: list[dict], task_id: int, error: str) -> None:
    task = next(t for t in tasks if t["id"] == task_id)
    task["status"] = "failed"
    task["error"] = error
    save_tasks(tasks)
```

### Step 5: Loop until all complete

```python
while True:
    task = get_next_task(tasks)
    if task is None:
        if all(t["status"] == "complete" for t in tasks):
            print("✅ All tasks complete")
        else:
            failed = [t for t in tasks if t["status"] == "failed"]
            blocked = [t for t in tasks if t["status"] == "pending"]
            print(f"🚨 Blocked: {len(failed)} failed, {len(blocked)} pending")
        break

    start_task(tasks, task["id"])
    try:
        execute(task)   # your execution layer
        complete_task(tasks, task["id"])
        print(f"✅ {task['task_key']} — {task['status']}")
    except Exception as e:
        fail_task(tasks, task["id"], str(e))
        print(f"❌ {task['task_key']} failed: {e}")
        # decide: abort or continue to next independent task
```

---

## tasks.json Query Writing Rules

The `query` field must be self-contained. The executing agent reads ONLY this field.

- ✅ Include exact file paths
- ✅ Include exact class/method names
- ✅ Include exact import paths
- ✅ Include the verification command if relevant (`dart format`, `flutter test`)
- ✅ Reference the specific annotation, parameter, or line to change for MODIFY tasks
- ❌ Never write "as described above" or "per the plan"
- ❌ Never reference TODO IDs or EC IDs in the query (those are metadata, not instructions)
- ❌ Never write "handle errors appropriately" — name the exact exception type and mapping

---

## Progress Dashboard (generated from tasks.json)

After each task execution, print:

```
Plan: auth_login_flow_20240310
─────────────────────────────────────────────────────────
Progress: 14/34 tasks complete (41%)

By type:    impl 10/21  test 3/8  verify 1/5  infra 0/0
By scenario: normal 8/12  edge 5/14  rare 1/8

Status breakdown:
  ✅ complete    14
  🔄 in_progress  1  (t14_add_loading_guard)
  ⏳ pending     18
  ❌ failed       1  (t8_malformed_json_handler — FormatException import missing)
  ⏭  skipped      0

Next executable: t15_create_login_page (sequence_order: 8)
Blocked by failed: t9_http409_mapping → depends on t8
─────────────────────────────────────────────────────────
```
