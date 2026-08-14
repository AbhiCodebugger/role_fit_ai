---
name: flutter-widget-architecture
description: >-
  Flutter presentational widget patterns, file-per-widget organization, and
  Riverpod-connected screens. Use when building UI components or screens.
---

# Widget Architecture

## Components, Not Builder Functions

Use widget classes (`StatelessWidget` / `StatefulWidget` / `ConsumerWidget`). Do not use functions that return widgets for reusable UI.

## Prefer Stateless / ConsumerWidget

Default to `StatelessWidget` or `ConsumerWidget`. Use `StatefulWidget` / `ConsumerStatefulWidget` only for local ephemeral UI state (e.g. `AnimationController`, `TextEditingController` with dispose).

## Presentational Widgets

- Accept values and callbacks via constructor
- No business logic, no Firebase, no direct repository calls
- Easy to widget-test

Riverpod wiring belongs in **screens** (see `flutter-riverpod`).

## File Organization

One public class per file. File name matches class name in snake_case.

```text
presentation/
  screens/
    login_screen.dart       # ConsumerWidget + provider calls
  providers/
    auth_provider.dart
  widgets/
    login_form.dart
```

**Never define private classes (`_Foo`) in the same file as another class.** Use `part` / `part of` for library-private helpers.

## Spacing

Prefer `Row` / `Column` `spacing` over interstitial `SizedBox` spacers. Use `DESIGN.md` tokens / theme spacing.

## Shared Values

Hoist repeated colors, sizes, and strings — avoid magic literals. Prefer `package:role_fit_ai/src/imports/imports.dart` where appropriate.
