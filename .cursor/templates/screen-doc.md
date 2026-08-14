# {Screen Name}

## Overview

{What the user sees and accomplishes on this screen.}

## Route

| Field | Value |
| ----- | ----- |
| Path | `/{path}` |
| Name | `{routeName}` |
| Auth required | yes / no |

## State Management

| Provider | Type | Notes |
| -------- | ---- | ----- |
| `{feature}ControllerProvider` | `StateNotifierProvider` / `Provider` | {…} |

## Composition

```mermaid
flowchart TD
  Screen[{Screen}Screen] --> Widgets[Presentational widgets]
  Screen --> Provider[{feature}Provider]
```

## Components Involved

| Component | File | Role |
| --------- | ---- | ---- |
| {Screen} | `lib/src/features/…/screens/…` | Watches providers, hosts UI |
| {Widget} | `lib/src/features/…/widgets/…` | Presentational UI |

## Navigation

| From | To | API |
| ---- | -- | --- |
| {…} | {…} | `context.go(…)` / `context.push(…)` |

## Change Impact

- [ ] {…}

## Related Flows

- [Feature: …](../../features/{feature}.md)
- [User flow: …](../../user-flows/{name}.md)
