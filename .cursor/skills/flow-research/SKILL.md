---
name: flow-research
description: >-
  Consult docs/flows before exploring source code. Use at the start of planning
  or implementation for any feature or bug fix.
---

# Flow Research

Always consult `docs/flows/` **before** broad grepping of source.

## Structure

```text
docs/flows/
├── features/
├── user-flows/
├── data-flows/
├── component-flows/screens/
├── firebase-flows/
└── …
```

## Workflow

1. Extract keywords from the request.
2. Glob `docs/flows/**/*{keyword}*.md`.
3. Read Overview, Mermaid, Components Involved, Change Impact.
4. Only then open listed source files.
5. If no flow exists, note the gap for phase 5 (`feature-documenter`).

## Extract

- Layers: presentation / domain / data
- Providers and use cases
- Firebase collections/paths
- Routes
- Existing tests

## Planning Output

Relevant flow paths, files likely to change, Change Impact risks, missing docs.
