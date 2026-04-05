# Phase 2b: TODO Checklist Output

## Role

After the technical plan is written, convert it into a **flat, ordered, executable TODO list**.
This is the single artifact a developer picks up and works through top-to-bottom.
Every TODO item must be atomic, verifiable, and tagged with its scenario coverage.

The TODO list is not a summary of Phase 2 — it is the **action form** of Phase 2.
Phase 4 will validate this list against the requirement, edge cases, and scenario coverage.

---

## Prompt Template (internal — agent thinks through this)

```
现在我需要把技术方案转换成一个可执行的 TODO 清单。

每一个 TODO 条目必须满足：
- 原子性：一个条目只做一件事，可以被独立完成和验证
- 明确性：开发者不需要做任何推断，直接按照描述执行
- 可追溯：每个条目标注它覆盖的场景类型（正常/边缘/极小概率）
- 有序性：按照依赖顺序排列，前置条件先完成

我会从三个维度生成 TODO：
1. 实现类 TODO（需要写代码的任务）
2. 验证类 TODO（需要确认某个行为的任务）
3. 测试类 TODO（需要写测试的任务）
```

---

## Bullet-Point Prompt Details

### TODO 条目结构规则

每个 TODO 条目必须包含：

- **编号**：`TODO-001`、`TODO-002`……全局唯一，有序
- **类型标签**：`[IMPL]` 实现 | `[VERIFY]` 验证 | `[TEST]` 测试
- **场景标签**：`[NORMAL]` 正常场景 | `[EDGE]` 边缘场景 | `[RARE]` 极小概率场景
- **文件**：精确到文件路径，可以是新建或已有
- **描述**：一句话，动词开头，说清楚做什么、在哪里做
- **验收条件**：这个 TODO 完成的判断标准（一句话）
- **依赖**：依赖哪些 TODO 先完成（可为空）

### 实现类 TODO 生成规则

- 按照 Phase 2 的实现顺序生成（domain → data → presentation）
- 每个文件至少有一个 TODO（新建文件）或多个 TODO（修改文件）
- 修改已有文件时，精确到"在哪个函数/类里添加什么"，不写"修改 auth_provider.dart"
- 涉及状态机的地方，每个状态转换单独一个 TODO
- 涉及错误处理的地方，每种错误类型单独一个 TODO（不合并成"处理所有错误"）

### 验证类 TODO 生成规则

- 每个 acceptance criteria 对应一个 `[VERIFY]` TODO
- 每个 High 风险 edge case 对应一个 `[VERIFY]` TODO
- 验证类 TODO 不是写代码，是确认行为——"启动 app，执行 X，确认 Y"
- 验证类 TODO 要在所有实现类 TODO 完成后才能执行

### 测试类 TODO 生成规则

- 来自 Phase 5 的测试计划，每个测试用例一个 `[TEST]` TODO
- 测试 TODO 要标注对应的实现 TODO 编号（测试什么）
- 测试 TODO 要标注对应的 EC 编号（如果有）
- 100% 覆盖率目标：所有 `[IMPL]` TODO 必须有至少一个 `[TEST]` TODO 对应

### 场景覆盖标签规则

**[NORMAL] 正常场景**

- 用户按照预期流程操作的场景
- 系统处于正常状态（有网络、已登录、数据完整）
- 输入值在合法范围内

**[EDGE] 边缘场景**

- 输入值在合法范围的边界（最大值、最小值、空值）
- 系统处于临界状态（即将超时、存储将满、token 即将过期）
- 用户操作在功能边界（第一次使用、最后一条数据）
- 来自 Phase 3 的 EC 清单

**[RARE] 极小概率场景**

- 用户几乎不会触发、但技术上存在的场景
- 并发操作（两个设备同时登录同一账号）
- 系统级故障（OOM、磁盘满、数据库损坏）
- 极端网络条件（300ms 内断网重连）
- 数据异常（API 返回理论上不应该出现的字段组合）
- 第三方服务降级（SDK 内部崩溃）

---

## Output Schema

```markdown
## Phase 2b: TODO Checklist

**总计：** XX 个 TODO | IMPL: XX | VERIFY: XX | TEST: XX
**场景覆盖：** NORMAL: XX | EDGE: XX | RARE: XX

---

### 实现类 TODO

| # | 类型 | 场景 | 文件 | 描述 | 验收条件 | 依赖 |
|---|---|---|---|---|---|---|
| TODO-001 | [IMPL] | [NORMAL] | lib/features/auth/domain/repositories/auth_repository.dart | 新建 AuthRepository 抽象接口，声明 `login(LoginParams) → Future<Either<Failure,User>>` | 文件存在，接口可被 impl 类 implements | — |
| TODO-002 | [IMPL] | [NORMAL] | lib/features/auth/data/models/user_model.dart | 新建 UserModel，实现 fromJson/toJson，添加 toEntity() 映射到 User | fromJson(validJson) 返回正确字段；toEntity() 返回 User 实例 | TODO-001 |
| TODO-003 | [IMPL] | [EDGE] | lib/features/auth/data/models/user_model.dart | 在 UserModel.fromJson 中处理 displayName 字段缺失的情况（nullable，默认 null） | fromJson(jsonWithoutDisplayName) 不抛异常，displayName = null | TODO-002 |
| TODO-004 | [IMPL] | [NORMAL] | lib/features/auth/data/datasources/auth_remote_datasource.dart | 新建 AuthRemoteDataSource，实现 login POST /auth/login，返回 UserModel | 调用时发出正确 URL 和 body，成功返回 UserModel | TODO-002 |
| TODO-005 | [IMPL] | [EDGE] | lib/features/auth/data/repositories/auth_repository_impl.dart | 在 AuthRepositoryImpl.login 中捕获 DioException，映射为 NetworkFailure | DioException → Left(NetworkFailure) | TODO-004 |
| TODO-006 | [IMPL] | [EDGE] | lib/features/auth/data/repositories/auth_repository_impl.dart | 在 AuthRepositoryImpl.login 中处理 HTTP 401，映射为 AuthFailure | 401 response → Left(AuthFailure("Invalid credentials")) | TODO-005 |
| TODO-007 | [IMPL] | [EDGE] | lib/features/auth/data/repositories/auth_repository_impl.dart | 在 AuthRepositoryImpl.login 中处理 HTTP 500，映射为 ServerFailure | 500 response → Left(ServerFailure) | TODO-005 |
| TODO-008 | [IMPL] | [RARE] | lib/features/auth/data/repositories/auth_repository_impl.dart | 在 AuthRepositoryImpl.login 中捕获 FormatException（malformed JSON），映射为 ParseFailure | FormatException → Left(ParseFailure) | TODO-005 |
| TODO-009 | [IMPL] | [RARE] | lib/features/auth/data/repositories/auth_repository_impl.dart | 在 AuthRepositoryImpl.login 中处理 HTTP 409，映射为 ConflictFailure | 409 response → Left(ConflictFailure) | TODO-005 |
| TODO-010 | [IMPL] | [NORMAL] | lib/features/auth/domain/usecases/login_usecase.dart | 新建 LoginUsecase，调用 AuthRepository.login，直接传递 Either 结果 | call(validParams) 返回 Right(User) | TODO-001 |
| TODO-011 | [IMPL] | [NORMAL] | lib/features/auth/presentation/providers/auth_provider.dart | 新建 AuthNotifier (Riverpod .autoDispose)，初始状态 AuthState.initial() | 初始化不抛异常，state = initial | TODO-010 |
| TODO-012 | [IMPL] | [NORMAL] | lib/features/auth/presentation/providers/auth_provider.dart | 在 AuthNotifier.login 中：调用前设 state = loading，成功设 authenticated(user) | loading → authenticated 状态序列正确 | TODO-011 |
| TODO-013 | [IMPL] | [EDGE] | lib/features/auth/presentation/providers/auth_provider.dart | 在 AuthNotifier.login 中：失败设 state = error(failure.message) | loading → error 状态序列正确 | TODO-011 |
| TODO-014 | [IMPL] | [EDGE] | lib/features/auth/presentation/providers/auth_provider.dart | 在 AuthNotifier.login 中添加 isLoading 守卫，重复调用时直接 return | 连续调用两次，网络请求只发出一次 | TODO-012 |
| TODO-015 | [IMPL] | [NORMAL] | lib/features/auth/presentation/pages/login_page.dart | 新建 LoginPage，包含 email 和 password TextFormField，Key 使用合约指定值 | 页面渲染，find.byKey('login_email_field') 成功 | TODO-011 |
| TODO-016 | [IMPL] | [EDGE] | lib/features/auth/presentation/pages/login_page.dart | 在 LoginPage 表单中添加 email 格式验证（非空 + 包含 @） | 空 email 提交 → 显示验证错误，不发网络请求 | TODO-015 |
| TODO-017 | [IMPL] | [EDGE] | lib/features/auth/presentation/pages/login_page.dart | 在 LoginPage 表单中添加 password 长度验证（≥6 字符） | password < 6 字符提交 → 显示验证错误 | TODO-015 |
| TODO-018 | [IMPL] | [NORMAL] | lib/features/auth/presentation/pages/login_page.dart | 在 LoginPage 中监听 AuthState，loading 时禁用提交按钮并显示 CircularProgressIndicator | state=loading 时按钮不可点击 | TODO-015 |
| TODO-019 | [IMPL] | [EDGE] | lib/features/auth/presentation/pages/login_page.dart | 在 LoginPage 中监听 AuthState.error，显示 Key('login_error_message') 的错误文本 | state=error 时 error message widget 可见 | TODO-015 |
| TODO-020 | [IMPL] | [NORMAL] | lib/core/router/app_router.dart | 在 AppRouter 中注册 /auth/login 路由，指向 LoginPage | GoRouter 能解析 /auth/login | TODO-015 |
| TODO-021 | [IMPL] | [EDGE] | lib/core/router/app_router.dart | 在 AppRouter redirect 中：已认证用户访问 /auth/login → 重定向到 /home | authenticated 状态下导航到 /auth/login 被拦截 | TODO-020 |

---

### 验证类 TODO

| # | 类型 | 场景 | 描述 | 验收条件 | 依赖 |
|---|---|---|---|---|---|
| TODO-022 | [VERIFY] | [NORMAL] | 启动 app（未登录），确认自动跳转到 /auth/login | URL = /auth/login，无报错 | TODO-001~021 全部完成 |
| TODO-023 | [VERIFY] | [NORMAL] | 输入合法凭据并提交，确认跳转到 /home | URL = /home，无报错 | TODO-022 |
| TODO-024 | [VERIFY] | [EDGE] | 输入错误密码提交，确认显示错误信息且不崩溃 | error message 可见，app 不崩溃 | TODO-022 |
| TODO-025 | [VERIFY] | [EDGE] | 快速连续点击两次提交，确认只发出一次网络请求 | 网络 tab 显示 1 次 POST /auth/login | TODO-022 |
| TODO-026 | [VERIFY] | [RARE] | 断开网络后提交，确认显示网络错误提示 | 显示 "Connection error"，不崩溃 | TODO-022 |

---

### 测试类 TODO

| # | 类型 | 场景 | 文件 | 描述 | 覆盖 IMPL | 覆盖 EC |
|---|---|---|---|---|---|---|
| TODO-027 | [TEST] | [NORMAL] | test/.../login_usecase_test.dart | 测试 LoginUsecase 在成功时返回 Right(User) | TODO-010 | — |
| TODO-028 | [TEST] | [EDGE] | test/.../login_usecase_test.dart | 测试 LoginUsecase 在 NetworkFailure 时返回 Left | TODO-010 | EC-03 |
| TODO-029 | [TEST] | [EDGE] | test/.../auth_repository_impl_test.dart | 测试 401 → AuthFailure 映射 | TODO-006 | EC-04 |
| TODO-030 | [TEST] | [RARE] | test/.../auth_repository_impl_test.dart | 测试 malformed JSON → ParseFailure | TODO-008 | — |
| TODO-031 | [TEST] | [NORMAL] | test/.../login_page_test.dart | 验证页面包含所有合约指定 Key | TODO-015 | — |
| TODO-032 | [TEST] | [EDGE] | test/.../login_page_test.dart | 测试空表单提交显示验证错误 | TODO-016,017 | EC-01,EC-02 |
| TODO-033 | [TEST] | [EDGE] | test/.../login_page_test.dart | 测试双击提交只触发一次 login 调用 | TODO-014 | EC-06 |
| TODO-034 | [TEST] | [RARE] | test/.../login_page_test.dart | 测试离开页面时 loading 不引发 setState 异常 | TODO-018 | EC-07 |

---

### 场景覆盖汇总

| 场景类型 | TODO 数量 | 说明 |
|---|---|---|
| [NORMAL] 正常场景 | 12 | 主流程完整覆盖 |
| [EDGE] 边缘场景 | 14 | 来自 Phase 3 EC 清单 |
| [RARE] 极小概率 | 8 | malformed JSON、断网、双击、离开页面等 |
| **合计** | **34** | |

### 未覆盖场景（明确标注）
| 场景 | 原因 | 负责方 |
|---|---|---|
| 两台设备同时登录同一账号 | 服务端行为，客户端无法控制 | 后端 + 未来 sprint |
| Token 在请求中途过期 | SecureStorage 尚未实现，延至 S007 | S007_infra_secure_storage |
```

---

## TODO 质量规则

- ❌ 不允许出现"处理所有错误"类型的 TODO —— 每种错误单独一条
- ❌ 不允许 `[RARE]` 场景为零 —— 极小概率场景是最容易被遗漏的
- ❌ 不允许 TODO 描述里出现"适当地"、"合理地"、"根据情况" —— 必须具体
- ❌ 不允许 `[IMPL]` TODO 没有对应的 `[TEST]` TODO
- ✅ `[VERIFY]` TODO 必须在所有 `[IMPL]` TODO 之后执行
- ✅ 未覆盖场景必须在"未覆盖场景"表中显式标注，不能静默忽略
