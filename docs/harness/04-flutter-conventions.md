---
description: Flutter coding conventions enforced across all coding agent sessions. Architecture, naming, patterns, anti-patterns.
globs: ["lib/**/*.dart", "test/**/*.dart"]
alwaysApply: true
---

# Flutter Coding Conventions

## Architecture: Feature-First Clean Architecture

```
lib/
├── core/
│   ├── errors/         # Failure, AppException classes
│   ├── router/         # go_router AppRouter
│   ├── theme/          # AppTheme, AppColors, AppTextStyles
│   ├── utils/          # Extensions, helpers
│   └── di/             # Dependency injection (Riverpod providers or get_it)
├── features/
│   └── <feature>/
│       ├── data/
│       │   ├── datasources/    # Remote and local
│       │   ├── models/         # JSON serializable DTOs
│       │   └── repositories/   # Implements domain interface
│       ├── domain/
│       │   ├── entities/       # Pure Dart objects
│       │   ├── repositories/   # Abstract interfaces
│       │   └── usecases/       # One class, one method: call()
│       └── presentation/
│           ├── pages/          # Full screens
│           ├── widgets/        # Feature-specific widgets
│           └── providers/      # Riverpod notifiers or Bloc
└── shared/
    ├── widgets/         # App-wide reusable widgets
    └── models/          # Shared entities
```

## Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Files | snake_case | `user_repository_impl.dart` |
| Classes | PascalCase | `UserRepositoryImpl` |
| Variables | camelCase | `isLoading` |
| Constants | camelCase (prefer const) | `const maxRetries = 3` |
| Providers (Riverpod) | camelCase + Provider suffix | `authStateProvider` |
| Blocs | PascalCase + Bloc/Cubit | `AuthBloc`, `CartCubit` |
| Events | PascalCase + noun phrase | `AuthLoginRequested` |
| States | PascalCase + adjective | `AuthLoading`, `AuthAuthenticated` |
| Pages | PascalCase + Page | `LoginPage` |
| Widgets | PascalCase (no suffix) | `PrimaryButton`, `UserAvatar` |
| Usecases | verb phrase | `LoginUsecase`, `FetchProductsUsecase` |

## State Management (Riverpod — default)

### Provider Pattern
```dart
// State class
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.error(String message) = _Error;
}

// Notifier
@riverpod
class AuthNotifier extends _$AuthNotifier {
  @override
  AuthState build() => const AuthState.initial();

  Future<void> login(String email, String password) async {
    state = const AuthState.loading();
    final result = await ref.read(loginUsecaseProvider).call(
      LoginParams(email: email, password: password),
    );
    result.fold(
      (failure) => state = AuthState.error(failure.message),
      (user) => state = AuthState.authenticated(user),
    );
  }
}
```

### Never do this:
```dart
// ❌ Business logic in widget
onPressed: () {
  final dio = Dio();
  final response = await dio.post('/login', data: {...});
  // ...
}
```

## Error Handling

Always use `Either<Failure, T>` (fpdart or dartz):

```dart
// Domain layer
abstract class AuthRepository {
  Future<Either<Failure, User>> login(LoginParams params);
}

// Data layer
class AuthRepositoryImpl implements AuthRepository {
  @override
  Future<Either<Failure, User>> login(LoginParams params) async {
    try {
      final dto = await _remoteDataSource.login(params.email, params.password);
      return Right(dto.toEntity());
    } on DioException catch (e) {
      return Left(NetworkFailure(e.message ?? 'Network error'));
    } on Exception catch (e) {
      return Left(UnknownFailure(e.toString()));
    }
  }
}
```

## Model Serialization

Use `freezed` + `json_serializable`:

```dart
@freezed
class UserModel with _$UserModel {
  const factory UserModel({
    required String id,
    required String email,
    String? displayName,
  }) = _UserModel;

  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);

  // Mapper to domain entity
  User toEntity() => User(id: id, email: email, displayName: displayName);
}
```

## Navigation (go_router)

```dart
// core/router/app_router.dart
@riverpod
GoRouter appRouter(AppRouterRef ref) {
  final authState = ref.watch(authStateProvider);

  return GoRouter(
    initialLocation: '/splash',
    redirect: (context, state) {
      final isAuth = authState is AuthAuthenticated;
      final isOnAuth = state.matchedLocation.startsWith('/auth');
      if (!isAuth && !isOnAuth) return '/auth/login';
      if (isAuth && isOnAuth) return '/home';
      return null;
    },
    routes: [
      GoRoute(path: '/auth/login', builder: (_, __) => const LoginPage()),
      GoRoute(path: '/home', builder: (_, __) => const HomePage()),
    ],
  );
}
```

## Widget Guidelines

```dart
// ✅ Always use const constructors
const PrimaryButton({super.key, required this.label, required this.onPressed});

// ✅ Extract widgets > 3 levels deep
// ✅ Use SizedBox instead of Container for spacing
const SizedBox(height: 16),

// ✅ Prefer Column/Row with mainAxisSize.min when content is dynamic
// ✅ Always provide semanticsLabel for accessibility on icons/images

// ❌ Never use MediaQuery in deep widget tree — pass via parameter or use LayoutBuilder
// ❌ Never use GlobalKey unless absolutely necessary
// ❌ Never setState inside initState directly — use addPostFrameCallback
```

## Testing Standards

Every feature must have:

```
test/features/<feature>/
├── data/
│   └── repositories/<name>_repository_test.dart
├── domain/
│   └── usecases/<name>_usecase_test.dart
└── presentation/
    └── pages/<name>_page_test.dart (widget test)
```

Minimum coverage per feature: **3 unit tests + 1 widget test**

```dart
// Unit test template
void main() {
  late MockAuthRemoteDataSource mockDataSource;
  late AuthRepositoryImpl repository;

  setUp(() {
    mockDataSource = MockAuthRemoteDataSource();
    repository = AuthRepositoryImpl(remoteDataSource: mockDataSource);
  });

  group('AuthRepository.login', () {
    test('returns User on success', () async {
      when(() => mockDataSource.login(any(), any()))
          .thenAnswer((_) async => tUserModel);

      final result = await repository.login(tLoginParams);

      expect(result, Right(tUser));
    });

    test('returns NetworkFailure on DioException', () async {
      when(() => mockDataSource.login(any(), any()))
          .thenThrow(DioException(requestOptions: RequestOptions()));

      final result = await repository.login(tLoginParams);

      expect(result, isA<Left<NetworkFailure, User>>());
    });
  });
}
```

## Pubspec Standard Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  # State management
  flutter_riverpod: ^2.5.x
  riverpod_annotation: ^2.3.x
  # Functional
  fpdart: ^1.1.x
  freezed_annotation: ^2.4.x
  json_annotation: ^4.8.x
  # Navigation
  go_router: ^13.x.x
  # Network
  dio: ^5.4.x
  # Storage
  flutter_secure_storage: ^9.x.x
  shared_preferences: ^2.2.x

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.x
  freezed: ^2.4.x
  json_serializable: ^6.7.x
  riverpod_generator: ^2.3.x
  mocktail: ^1.0.x
  flutter_lints: ^3.0.x
```
