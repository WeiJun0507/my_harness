# Phase 5: Test Cases

## Role

Generate a complete test suite for the requirement, targeting 100% code coverage
of all new and modified code from Phase 2.
Every edge case from Phase 3 must map to at least one test.
Tests must be concrete — file path, class name, method name, assertion.

---

## Prompt Template (internal — agent thinks through this)

```
现在我需要为这份执行计划生成完整的测试方案。

目标：100% 的新增代码测试覆盖率。

我会按照三个测试层次来组织：
1. 单元测试（Unit Tests）：测试独立的类和函数
2. 集成测试（Widget/Integration Tests）：测试组件之间的协作
3. 验收测试（Acceptance / E2E）：验证 Phase 1 的 acceptance criteria

每一个 Phase 3 的 edge case 必须对应至少一个测试用例。
```

---

## Bullet-Point Prompt Details

### Layer 1: Unit Tests (Domain + Data layers)

For each Usecase:

- Test the happy path: valid input → correct output
- Test each failure type: each `Left` return case has its own test
- Test input validation: invalid params → correct failure type
- Mock all dependencies (repository, external services)
- Never let unit tests touch the network, file system, or real DI container

For each Repository Implementation:

- Test success path: data source returns valid data → correct entity returned
- Test each error mapping: each exception type → correct Failure subclass
- Test null/empty responses: empty list, null body, missing required fields
- Mock data sources — never call real network

For each Data Source:

- Test request construction: correct URL, headers, body
- Test response parsing: valid JSON → correct model
- Test malformed response: missing fields → correct exception thrown
- Use mock HTTP client (mockito/mocktail or dio interceptor mock)

For each Model:

- Test `fromJson`: valid JSON → correct model fields
- Test `fromJson`: missing optional fields → default values used
- Test `fromJson`: null required field → exception thrown (or null safety error)
- Test `toJson`: model → correct JSON map (round-trip test)
- Test `toEntity()`: model → correct domain entity mapping

### Layer 2: Widget / Integration Tests (Presentation layer)

For each Page/Screen:

- Renders correctly in initial state (empty form, no errors)
- Renders correctly in loading state (spinner visible, submit disabled)
- Renders correctly in error state (error message visible, form re-enabled)
- Renders correctly in success state (if applicable — or navigation verified)
- All contract-specified widget Keys are findable in the widget tree
- Form validation triggers correctly (submitting empty form → validation errors)
- Tapping submit with valid input → provider method is called
- Use `ProviderScope` with overridden mocked providers — never use real providers

For each Notifier / Bloc:

- Initial state is correct
- Each action produces the expected state sequence (e.g., initial → loading → authenticated)
- Error action produces error state with correct message
- StateNotifier dispose does not throw
- Use fake implementations of usecases, not mocks of mocks

### Layer 3: Acceptance Tests (maps to Phase 1 criteria)

For each acceptance criterion from Phase 1:

- Write one integration test that verifies it end-to-end within the Flutter widget tree
- These tests use real providers with mocked data sources (not mocked usecases)
- Each test corresponds 1:1 to an AC ID

### Edge Case → Test Mapping (mandatory)

Every edge case from Phase 3 must have at least one test:

- EC-01 (empty email) → unit test on form validator + widget test
- EC-06 (double submit) → widget test: tap twice rapidly, assert single network call
- EC-07 (navigate away) → widget test: pump page, trigger login, pop, verify no state error

---

## Output Schema

```markdown
## Phase 5: Test Cases

### Test File Structure
test/
├── features/auth/
│   ├── data/
│   │   ├── auth_repository_impl_test.dart
│   │   └── auth_remote_datasource_test.dart
│   ├── domain/
│   │   └── login_usecase_test.dart
│   └── presentation/
│       ├── login_page_test.dart
│       └── auth_notifier_test.dart
└── acceptance/
    └── login_acceptance_test.dart

---

### Unit Tests

#### login_usecase_test.dart
**Class under test:** `LoginUsecase`
**Dependencies mocked:** `AuthRepository`

| Test ID | Test Name | Input | Expected Output | EC Coverage |
|---|---|---|---|---|
| UT-01 | returns User on valid credentials | LoginParams(email, password) | Right(User) | Happy path |
| UT-02 | returns NetworkFailure on timeout | params → repo throws DioException | Left(NetworkFailure) | EC-03 |
| UT-03 | returns AuthFailure on 401 | params → repo returns Left(AuthFailure) | Left(AuthFailure) | EC-04 |
| UT-04 | returns UnknownFailure on 500 | params → repo throws Exception | Left(UnknownFailure) | EC-05 |

```dart
// Example: UT-01
test('returns Right(User) on valid credentials', () async {
  when(() => mockRepo.login(tParams)).thenAnswer((_) async => Right(tUser));
  final result = await usecase.call(tParams);
  expect(result, Right(tUser));
  verify(() => mockRepo.login(tParams)).called(1);
});
```

#### auth_repository_impl_test.dart

**Class under test:** `AuthRepositoryImpl`
**Dependencies mocked:** `AuthRemoteDataSource`

| Test ID | Test Name | Input | Expected Output | EC Coverage |
|---|---|---|---|---|
| UT-05 | maps UserModel to User entity on success | valid response | Right(User) | Happy path |
| UT-06 | returns NetworkFailure on DioException | datasource throws DioException | Left(NetworkFailure) | EC-03 |
| UT-07 | returns AuthFailure on 401 | datasource throws 401 | Left(AuthFailure) | EC-04 |
| UT-08 | returns ServerFailure on 500 | datasource throws 500 | Left(ServerFailure) | EC-05 |
| UT-09 | returns ParseFailure on malformed JSON | datasource throws FormatException | Left(ParseFailure) | Validation gap fix |
| UT-10 | returns ConflictFailure on 409 | datasource throws 409 | Left(ConflictFailure) | Validation gap fix |

---

### Widget Tests

#### login_page_test.dart

**Widget under test:** `LoginPage`
**Providers overridden:** `authStateProvider` (via ProviderScope override)

| Test ID | Test Name | Scenario | Assertion | EC Coverage |
|---|---|---|---|---|
| WT-01 | renders all contract keys | initial state | find.byKey for all 4 keys | — |
| WT-02 | shows validation error on empty submit | tap submit without input | find error text | EC-01, EC-02 |
| WT-03 | shows loading spinner on submit | state = loading | find CircularProgressIndicator | — |
| WT-04 | shows error message on auth failure | state = error("Invalid credentials") | find error message text | EC-04 |
| WT-05 | disables submit button while loading | state = loading | submit button is disabled | EC-06 |
| WT-06 | double tap submit only triggers once | tap submit twice rapidly | verify loginCalled once | EC-06 |

```dart
// Example: WT-06
testWidgets('double tap submit only triggers login once', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [authStateProvider.overrideWith(() => FakeAuthNotifier())],
      child: const MaterialApp(home: LoginPage()),
    ),
  );
  await tester.enterText(find.byKey(const Key('login_email_field')), 'a@b.com');
  await tester.enterText(find.byKey(const Key('login_password_field')), 'pass123');
  await tester.tap(find.byKey(const Key('login_submit_button')));
  await tester.tap(find.byKey(const Key('login_submit_button'))); // second tap
  await tester.pump();
  expect(fakeNotifier.loginCallCount, equals(1)); // only called once
});
```

---

### Acceptance Tests

#### login_acceptance_test.dart

Maps to Phase 1 acceptance criteria:

| AC ID | Test Name | Flow | Assertion |
|---|---|---|---|
| AC-01 | login button triggers auth call | fill form + tap submit | authNotifier.login called |
| AC-02 | valid login navigates to /home | success response → check router | current location = /home |
| AC-03 | invalid login shows error, no crash | error response → check UI | error message visible, no exception |

---

### Coverage Report Target

| File | New Lines | Tests Covering | Target Coverage |
|---|---|---|---|
| login_usecase.dart | ~30 | UT-01 to UT-04 | 100% |
| auth_repository_impl.dart | ~60 | UT-05 to UT-10 | 100% |
| login_page.dart | ~120 | WT-01 to WT-06, AC-01 to AC-03 | 100% |
| auth_notifier.dart | ~40 | auth_notifier_test | 100% |

**Total new code:** ~250 lines | **Total tests:** 19 | **Target: 100% coverage**

```

---

## Test Quality Rules

- ❌ Never write a test that always passes regardless of implementation
- ❌ Never assert `expect(result, isNotNull)` — always assert the exact value
- ❌ Never use `sleep()` or fixed `Duration` delays in tests — use `pump()` and `pumpAndSettle()`
- ✅ Every test must have exactly one reason to fail
- ✅ Test names must describe: what is being tested + under what condition + what is expected
- ✅ All mocks must use `verify()` to assert they were called the expected number of times
- ✅ Every EC from Phase 3 must appear in the EC Coverage column of at least one test
