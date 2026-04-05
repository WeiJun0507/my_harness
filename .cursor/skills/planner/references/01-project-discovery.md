# Phase 1: Project Discovery

## Role

Collect the minimum necessary context before planning begins.
Ask focused questions — do not overwhelm the user.
All answers feed directly into Phase 2 plan construction.

---

## When to Run This Phase

Run Phase 1 if ANY of the following is missing from the user's input:

- Where to start reading the project (entry file / module)
- What the core files involved are
- What "done" looks like (expected completion state)

If the user has already provided all three → skip Phase 1, go to Phase 2.

---

## Prompt Template

Ask the following questions. Group them in a single message — never ask one at a time.

```
在我开始生成执行计划之前，我需要了解一些项目背景：

**① 从哪里开始了解项目？**
- 请提供入口文件路径，例如 `lib/main.dart`、`src/index.ts`
- 或者描述项目的主模块结构
- 如果有 README 或架构文档，可以直接指向它

**② 核心文件是哪些？**
- 这个需求直接涉及的文件（页面、组件、服务、数据层）
- 这个需求依赖的现有接口或抽象类
- 如果你不确定，可以描述功能区域，我来推断

**③ 预期的完成状态是什么？**
- 功能角度：用户能做什么 / 系统会有什么行为
- 技术角度：哪些文件会被新增 / 修改 / 删除
- 验收角度：怎么判断这个需求"做完了"
```

---

## Bullet-Point Prompt Details

When processing user's answers, extract and record:

- **Entry point**
  - Exact file path(s) where this feature's execution begins
  - The layer it belongs to (presentation / domain / data / infra)
  - Any existing routing or DI registration related to this entry

- **Core files**
  - Files that will be **created** (new)
  - Files that will be **modified** (existing — highest risk of regression)
  - Files that will be **read but not changed** (interfaces, models, constants)
  - Files that are **out of scope** (explicitly excluded to prevent scope creep)

- **Expected completion state**
  - User-visible behavior: what can the user do after this is done?
  - System behavior: what state changes, what data flows, what side effects
  - Acceptance criteria: minimum 3 concrete, verifiable statements
  - What failure looks like: what should NOT happen

---

## Output of Phase 1

Produce a structured context block that Phase 2 will read:

```
### Phase 1 Context Block

**Entry point:** lib/features/auth/presentation/pages/login_page.dart
**Core files (create):** login_usecase.dart, auth_repository_impl.dart
**Core files (modify):** app_router.dart, auth_provider.dart
**Core files (read-only):** user_entity.dart, failure.dart
**Out of scope:** registration flow, password reset, biometrics

**Completion state:**
- User can enter email + password and tap submit
- Valid credentials → navigate to /home
- Invalid credentials → show inline error message
- Loading state shown while request is in-flight

**Acceptance criteria:**
1. Login button triggers auth call
2. Success navigates to /home
3. Failure shows error without crashing
```

---

## Discovery Anti-Patterns

- ❌ Do not ask more than 3 questions — the user gave you a requirement already
- ❌ Do not ask about technology stack unless completely absent from context
- ❌ Do not ask about timelines or team structure — irrelevant to plan quality
- ✅ If the user can't name exact files, accept a description and infer the files
- ✅ If the project structure is known from earlier in the conversation, skip asking
