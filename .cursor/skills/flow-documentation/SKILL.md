---
name: flow-documentation
description: >-
  Update docs/flows after architecture changes. Use after implementing features,
  routes, Firebase data access, or renaming files/types.
---

# Flow Documentation

| Change | Update |
| ------ | ------ |
| New feature | `docs/flows/features/<feature>.md` |
| New / changed screen | `component-flows/screens/` |
| User journey change | `user-flows/` |
| Auth / Firestore / Storage | `firebase-flows/` |
| Rename/move files | All path references |

Also follow `feature-documentation` for mandatory feature + screen docs.

## Mermaid

Use `<br/>` inside node labels — never `\n`.

```mermaid
flowchart LR
  UI --> Provider
  Provider --> UseCase
  UseCase --> Repository
  Repository --> Firebase
```

## Checklist

- [ ] Paths resolve from repo root (`lib/src/…`)
- [ ] Change Impact lists providers, use cases, datasources, routes, tests
- [ ] Related Flows linked
