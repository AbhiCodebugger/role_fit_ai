---
name: conventional-commits
description: >-
  Conventional commit format and scopes for Flutter + Firebase client projects.
  Use when writing git commit messages.
---

# Conventional Commits

```text
<type>(<scope>): <description>
```

## Types

`feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, `build`, `revert`

## Scopes

| Scope | Description |
| ----- | ----------- |
| `app` | App-wide Flutter changes |
| `feature/<name>` | Feature under `lib/src/features/` |
| `firebase` | Firebase client / rules / config |
| `core` | Shared (`shared/`, `services/`, `utils/`) |
| `docs` | Flow / feature documentation |
| `test` | Cross-cutting test infra |
| `ci` | CI configuration |

## Examples

```text
feat(feature/auth): add login provider and sign-in use case
fix(firebase): map permission-denied to Failure
docs(feature/profile): add profile screen flow
test(feature/auth): cover AuthController login failure
```

Imperative mood, lowercase description, no trailing period. Body explains **why** when non-obvious.
