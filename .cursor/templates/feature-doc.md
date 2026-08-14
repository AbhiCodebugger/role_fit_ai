# {Feature Name} Feature

## Overview

{What this feature owns and why it exists.}

## Domain Boundaries

- **In scope:** {…}
- **Out of scope:** {…}

## Public Use Cases

| Use Case | Description |
| -------- | ----------- |
| `{Verb}{Noun}UseCase` | {…} |

## Repository Contracts

| Repository | Methods |
| ---------- | ------- |
| `{Feature}Repository` | {…} |

## Architecture

```mermaid
flowchart LR
  UI --> Provider
  Provider --> UseCase
  UseCase --> Repository
  Repository --> Firebase
```

## Components Involved

| Component | File | Role |
| --------- | ---- | ---- |
| {Name} | `lib/src/features/{feature}/…` | {Role} |

## Dependencies

- `lib/src/shared/…`, `services/…`
- Other features: {none | list}

## Tests

| Area | Path |
| ---- | ---- |
| Use cases | `test/features/{feature}/domain/…` |
| Providers | `test/features/{feature}/presentation/…` |
| Repository | `test/features/{feature}/data/…` |

## Change Impact

- [ ] {File or behavior that breaks if this feature changes}

## Related Flows

- [Screen: …](../component-flows/screens/{screen}.md)
- [Firebase: …](../firebase-flows/{name}.md)
