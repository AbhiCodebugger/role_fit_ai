---
name: feature-documentation
description: >-
  Required documentation for each feature and screen under docs/flows.
  Use when creating or updating feature docs, screen docs, or firebase-flows.
---

# Feature & Screen Documentation

## Mandatory Artifacts

| Artifact | Path |
| -------- | ---- |
| Feature | `docs/flows/features/<feature>.md` |
| Screen | `docs/flows/component-flows/screens/<screen>.md` |
| Firebase flow (when relevant) | `docs/flows/firebase-flows/<name>.md` |

Templates: `.cursor/templates/feature-doc.md`, `screen-doc.md`, `flow-doc.md`.

## Required Sections

1. Overview  
2. Mermaid  
3. Components Involved (real file paths)  
4. Change Impact  
5. Related Flows  

## Feature Extras

- Domain boundaries, use cases, repository contracts
- Test locations under `test/features/<feature>/`

## Screen Extras

- Route path / name (`app_routes.dart`)
- Providers used
- Widget composition and navigation in/out

## Layer Diagram

```mermaid
flowchart LR
  UI --> Provider
  Provider --> UseCase
  UseCase --> Repository
  Repository --> Firebase
```

## When to Update

- New feature/screen → docs in the same PR
- Architecture change → update Mermaid + Change Impact
- New Auth/Firestore/Storage access → `firebase-flows/`
