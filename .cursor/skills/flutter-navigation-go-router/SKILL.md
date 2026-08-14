---
name: flutter-navigation-go-router
description: >-
  go_router Navigation 2.0 setup, redirects, and deep links. Use when adding
  routes, auth redirects, or navigation between features.
---

# go_router

## Placement

Central config: `lib/src/routing/app_router.dart` (+ `app_routes.dart`). Do not scatter route tables.

## Conventions

- Prefer named routes from central config — avoid hard-coded path strings in widgets when a name exists.
- `context.go()` replaces the stack; `context.push()` pushes on top.
- Auth gates / redirects live in the router — not inside individual screens.
- Use `rootContext` from the global navigator helper when services need navigation — never pass `BuildContext` into services.

## Feature Registration

1. Create the screen under `lib/src/features/<feature>/presentation/screens/`.
2. Register the route in `app_router.dart` / `app_routes.dart`.
3. Update `docs/flows/component-flows/screens/<screen>.md`.

## Anti-Patterns

- Navigating from deep presentational widgets without a callback / provider listener
- Multiple `GoRouter` instances
- Ad-hoc `Navigator.push` for app-level screens
