---
name: flutter-clean-architecture
description: >-
  Feature-wise Clean Architecture for Flutter (presentation, domain, data).
  Use when creating features, enforcing layer boundaries, or organizing
  lib/src/features.
---

# Flutter Clean Architecture

## Canonical Layout

```text
lib/src/
├── features/<feature>/
│   ├── data/           # models, datasources, repository impls
│   ├── domain/         # entities, repo contracts, use cases
│   └── presentation/   # screens, widgets, providers (Riverpod)
├── routing/            # go_router
├── services/           # singletons (Auth, Dio, Hive, …)
├── shared/
└── theme/
```

## Dependency Rule

```text
presentation → domain ← data
```

| Layer | May import | Must not import |
| ----- | ---------- | --------------- |
| domain | Dart core, pure packages | Flutter UI, Firebase, `data/` |
| presentation | domain, Flutter, Riverpod | Firebase SDKs, datasources/models |
| data | domain, Firebase SDKs, DTOs | presentation widgets/providers |

## Responsibilities

- **Entity** — pure domain object; no `fromJson` / `toJson`.
- **Use case** — one business action (`call()`); depends on abstract repository.
- **Repository (abstract)** — domain contract.
- **Repository (impl)** — data; coordinates datasources + mappers.
- **Datasource / service** — Firebase, Dio, Hive via `lib/src/services/` or feature data.
- **Provider** — presentation state; calls use cases / repo contracts only.

## Checklist for New Features

- [ ] Folder under `lib/src/features/<feature>/` with needed layers
- [ ] Abstract repository (+ use cases when non-trivial) before UI
- [ ] No Firebase imports outside `data/` / `services/`
- [ ] Feature doc at `docs/flows/features/<feature>.md`
