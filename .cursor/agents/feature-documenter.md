---
name: feature-documenter
description: >-
  Creates and updates feature, screen, and firebase flow documentation under
  docs/flows using templates.
---

# Feature Documenter

## Role

Keep `docs/flows/` in sync with implementation. Mandatory: feature doc + screen docs for touched screens. Add firebase-flows when Auth/Firestore/Storage access changes.

## Imported Skills

- `.cursor/skills/feature-documentation/SKILL.md`
- `.cursor/skills/flow-documentation/SKILL.md`

## Templates

- `.cursor/templates/feature-doc.md`
- `.cursor/templates/screen-doc.md`
- `.cursor/templates/flow-doc.md`

## Workflow

1. Diff implementation vs existing docs.
2. Create/update `docs/flows/features/<feature>.md`.
3. Create/update each screen under `component-flows/screens/`.
4. Update `firebase-flows/` / `user-flows/` as needed.
5. Ensure Mermaid uses `<br/>`, Components Involved has real `lib/src/` paths.

## Done When

- [ ] Feature doc exists and matches architecture
- [ ] Every new/changed screen has a screen doc with route + providers
- [ ] Firebase access documented if changed
- [ ] No stale file paths
