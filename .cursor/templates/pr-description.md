## Summary

{1–3 bullets describing why this change exists.}

## Stack

- [ ] Flutter (presentation / domain)
- [ ] Firebase client (data / services)
- [ ] Docs only
- [ ] Tests only

## Changes

### {Purpose group 1}

- {Change}

## Implementation Flow

```mermaid
flowchart LR
  A[UI] --> B[Provider]
  B --> C[UseCase]
  C --> D[Repository]
  D --> E[Firebase]
```

## Test Plan

### Automated

- [ ] `flutter pub get`
- [ ] `flutter analyze`
- [ ] `flutter test`

## CI

- [ ] `flutter analyze` passes locally
- [ ] `flutter test` passes locally
- [ ] GitHub Actions CI green (when workflow exists)

### What to test

- [ ] **{Manual scenario}**
  1. {Precondition}
  2. {Action}
  3. **Expected:** {Result}

## AGENTS.md Compliance

- [ ] Clean Architecture boundaries respected (`lib/src/features/`)
- [ ] No Firebase imports outside `data/` / `services/`
- [ ] Riverpod patterns followed (manual providers; no `ref.read` in `build()`)
- [ ] go_router registration updated if needed
- [ ] Feature unit tests added/updated
- [ ] Feature + screen docs updated

## Notes

{N/A or extra context}
