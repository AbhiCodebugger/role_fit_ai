---
name: naming-conventions
description: >-
  Naming conventions for Flutter Clean Architecture with Riverpod, use cases,
  repositories, and Firebase datasources. Use when naming types or files.
---

# Naming Conventions

## Types

| Type | Convention | Example |
| ---- | ---------- | ------- |
| Classes / widgets | PascalCase | `UserCard`, `LoginScreen` |
| Provider | `{feature}…Provider` | `authControllerProvider` |
| Controller / notifier | `{Feature}Controller` | `AuthController` |
| Use case | `{Verb}{Noun}UseCase` | `SignInUseCase` |
| Repository (abstract) | `{Feature}Repository` | `AuthRepository` |
| Repository impl | `{Feature}RepositoryImpl` | `AuthRepositoryImpl` |
| Datasource | `{Feature}{Remote\|Local}DataSource` | `AuthRemoteDataSource` |
| Service singleton | `{Name}Service` | `AuthService` |
| Entity | noun | `User` |
| DTO / model | `{Name}Model` | `UserModel` |
| Failure | `Failure` | via `FutureEither` / `runTask()` |

## Methods and Variables

| Type | Convention | Example |
| ---- | ---------- | ------- |
| Methods / variables | camelCase | `loadUser()`, `isLoading` |
| Private | `_` prefix | `_mapToEntity()` |

## Files

| Type | Convention | Example |
| ---- | ---------- | ------- |
| Dart files | snake_case matching class | `auth_provider.dart` |
| Tests | `{name}_test.dart` | `auth_controller_test.dart` |

## Routes

- Paths/names in `lib/src/routing/app_routes.dart` — prefer named routes from central config.

## Anti-Patterns

- Introducing Bloc/GetX controllers as the primary state pattern
- Firebase type names leaking into domain (`DocumentSnapshot` as an entity field)
