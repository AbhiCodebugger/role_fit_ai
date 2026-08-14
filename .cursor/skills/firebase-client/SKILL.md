---
name: firebase-client
description: >-
  Firebase client SDK patterns for Auth, Firestore, Storage behind the data
  layer and services. Use when implementing datasources, repositories, mappers,
  or Firebase error mapping. No Cloud Functions.
---

# Firebase Client SDK

Client-only Firebase: Flutter talks to Auth, Firestore, and Storage directly. No Cloud Functions in this workflow.

## Boundary

```text
UI → Provider → UseCase → Repository (abstract)
                              ↓
                     RepositoryImpl / services
                              ↓
                     firebase_* packages
```

- Import Firebase SDKs only in `data/` and `lib/src/services/` — never widgets or domain.
- Domain and presentation never see `DocumentSnapshot`, Firebase `User`, or `FirebaseException`.

## Datasource / Service Pattern

Prefer existing service singletons (`AuthService.instance`, etc.) and repository impls that map to domain entities via `runTask()` / `FutureEither`.

## Firestore / Storage

- Map snapshots → DTO → domain entity.
- Named path constants — no magic strings.
- Do not pass Firebase `Reference` / snapshot types into presentation.

## Error Mapping

Map Firebase/network errors to domain `Failure` in data/services. Do not leak `DioException` or `FirebaseException` to UI.

## Anti-Patterns

- Firebase calls inside widgets or providers beyond calling repositories/use cases
- Silent empty `catch` blocks
- Re-initializing Firebase in features (use app init in `lib/main.dart`)
