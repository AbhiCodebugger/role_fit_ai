---
name: flutter-riverpod
description: >-
  Riverpod state management for Flutter features (manual providers, no
  riverpod_generator). Use when implementing providers, controllers, or wiring
  UI to use cases/repositories.
---

# Riverpod

## Rules (from AGENTS.md)

- `ConsumerWidget` / `ConsumerStatefulWidget` for reactive UI.
- Providers live under `presentation/providers/`.
- `ref.watch` in `build()`; `ref.read` in callbacks — never `ref.read` in `build()`.
- One root `ProviderScope` only — do not nest another.
- **No** `@riverpod` / `riverpod_generator` — define providers manually.

## Pattern

```text
Screen (ConsumerWidget)
  → Provider / StateNotifierProvider
    → UseCase or Repository (domain contract)
```

```dart
final authRepositoryProvider = Provider<AuthRepository>((ref) {
  return AuthRepositoryImpl();
});

final authControllerProvider =
    StateNotifierProvider<AuthController, bool>((ref) {
  return AuthController(repository: ref.read(authRepositoryProvider));
});
```

- Controllers/notifiers call use cases or repository abstractions — not Firebase SDKs.
- Map `Failure` / `FutureEither` to UI (loading, toast, navigation).
- Presentational widgets stay parameter-driven; watch providers in screens/shells.

## Anti-Patterns

- `ref.read` inside `build()`
- Second `ProviderScope`
- Firebase / Dio / Hive calls from widgets or domain
- Introducing Bloc, GetX, or another state library
