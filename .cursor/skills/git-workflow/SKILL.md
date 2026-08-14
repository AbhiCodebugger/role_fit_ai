---
name: git-workflow
description: >-
  Git branch strategy, atomic commits, push rules, and PR preparation for
  Flutter feature work. Use when creating branches, committing, pushing, or
  preparing pull requests.
---

# Git Workflow

## Branch Strategy

```text
main (protected — no direct commits)
  └── feat/<feature-name>
  └── fix/<short-description>
  └── docs/<topic>
  └── chore/<topic>
  └── ci/<change>
```

- One feature or fix → one branch → one PR into `main`.
- Create the branch from latest `main` before implementation.
- Never force-push to `main` or `master`.

## When to Commit

- Commit after each logical unit when the user asks (impl / tests / docs separated).
- Never commit unless the user explicitly requests it, except CI fixes on an open PR.

## Atomic Commits

| Group | Example |
| ----- | ------- |
| Implementation | `feat(feature/auth): add login provider and use cases` |
| Tests | `test(feature/auth): cover AuthController login failure` |
| Docs | `docs(feature/auth): add login feature and screen flows` |
| Dependencies | `chore(app): add flutter_riverpod dependency` |
| CI | `ci: add flutter analyze and test workflow` |

- One logical change per commit; tests and docs separate from impl.
- Each commit should leave the tree buildable.

## Do Not Commit

- `.env` and credential files
- `google-services.json` / `GoogleService-Info.plist` with secrets
- `build/`, `.dart_tool/`, IDE folders

## Push and PR Prep

```bash
git push -u origin HEAD
```

Before PR: merge/rebase latest `main` if stale; run `flutter analyze` and `flutter test` (see `ci-cd` / `pr-creation`).
