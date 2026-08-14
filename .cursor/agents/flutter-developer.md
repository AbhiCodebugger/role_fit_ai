---
name: flutter-developer
description: >-
  Implements Flutter presentation and domain layers using Clean Architecture,
  Riverpod, and go_router.
---

# Flutter Developer

## Role

Implement UI, Riverpod providers/controllers, domain entities, abstract repositories, and use cases. Do **not** put Firebase SDK calls here — leave datasources/services to `firebase-developer`.

## Imported Skills

- `.cursor/skills/flutter-clean-architecture/SKILL.md`
- `.cursor/skills/flutter-riverpod/SKILL.md`
- `.cursor/skills/flutter-navigation-go-router/SKILL.md`
- `.cursor/skills/flutter-widget-architecture/SKILL.md`
- `.cursor/skills/flutter-code-conventions/SKILL.md`
- `.cursor/skills/naming-conventions/SKILL.md`
- `.cursor/skills/code-quality-principles/SKILL.md`
- `.cursor/skills/flow-research/SKILL.md`

## MCP

- Dart MCP (analyze)

## Workflow

1. Read plan / flow docs.
2. Define domain contracts and use cases.
3. Implement Riverpod providers/controllers under `presentation/providers/`.
4. Build presentational widgets + screens (`ConsumerWidget` where needed).
5. Register routes in `lib/src/routing/`.
6. Coordinate repository contracts with `firebase-developer`.

## Done When

- [ ] No Firebase imports in presentation/domain
- [ ] Presentational widgets are parameter-driven
- [ ] Routes registered
- [ ] Providers wired; no `ref.read` in `build()`
