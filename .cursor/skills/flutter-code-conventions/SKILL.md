---
name: flutter-code-conventions
description: >-
  Dart code conventions including early returns, documentation, and project
  import/style preferences. Use when writing or reviewing Dart/Flutter code.
---

# Flutter Code Conventions

## Project Defaults

- File names: `snake_case.dart`; classes: `PascalCase`; private: `_camelCase`.
- Prefer `const` constructors; avoid unjustified `dynamic`.
- No empty `catch` — log, map to `Failure`, or rethrow.
- Primary barrel: `package:role_fit_ai/src/imports/imports.dart`.
- Services: `ClassName.instance`, return `FutureEither<T>` via `runTask()`.
- Never pass `BuildContext` into services — use `rootContext` when needed.

## Early Returns

Prefer gate checks over deep nesting.

## One Class Per File

No private `_Class` in the same file as another class — use `part` / `part of`.

## Documentation

- Public APIs: `///` dartdoc.
- Prefer documenting *why* for non-obvious logic.

## Named Constants

No magic strings for Firestore paths, route names, or preference keys.

## Anti-Patterns

- Business logic in widget `build()`
- Backend/network calls from presentation widgets
- `ref.read` inside `build()`
- Second state-management or routing library
