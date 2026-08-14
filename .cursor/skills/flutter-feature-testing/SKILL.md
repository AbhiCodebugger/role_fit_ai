---
name: flutter-feature-testing
description: >-
  Per-feature unit tests for use cases, providers/controllers, and repositories.
  Use when writing or reviewing tests under test/.
---

# Feature Testing

## Required Coverage Per Feature

| Layer | Test type | Tooling |
| ----- | --------- | ------- |
| Use cases | Unit | `mocktail` / `mockito` |
| Providers / controllers | Unit | `flutter_riverpod` + mocks |
| Repository impl | Unit | mocked datasources/services |
| Presentational widgets | Widget (encouraged) | `flutter_test` |

## Layout

```text
test/features/<feature>/
  domain/
  presentation/providers/
  data/repositories/
  presentation/widgets/   # optional
```

Mirror `lib/src/features/<feature>/` as closely as practical.

## Use Case Example

```dart
test('SignInUseCase returns Failure on repository error', () async {
  when(() => repository.signIn(any(), any()))
      .thenAnswer((_) async => left(const Failure.network()));
  final result = await useCase(email: 'a@b.com', password: 'x');
  expect(result, left(const Failure.network()));
});
```

## Provider / Controller

Construct the notifier/controller with mocked repos or use cases. Assert state transitions and that failures map to UI-facing results. Prefer `ProviderContainer` overrides in Riverpod tests.

## Repository

Mock datasources/services; assert mapping to entities and failure conversion. Do not hit real Firestore/Auth in unit tests.

## Checklist

- [ ] Use-case tests for each public use case
- [ ] Provider/controller tests for success, failure, key transitions
- [ ] Repository tests for mapping + error mapping
- [ ] No Firebase network in unit tests
