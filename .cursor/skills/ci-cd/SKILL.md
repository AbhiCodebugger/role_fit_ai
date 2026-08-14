---
name: ci-cd
description: >-
  GitHub Actions CI expectations, local pre-push checks, and agent rules for
  fixing CI failures. Use before pushing, opening PRs, or when CI fails on a
  branch.
---

# CI/CD

## Workflow Location

Default CI file in the target repo:

```text
.github/workflows/ci.yml
```

Template to copy from this kit: `.cursor/templates/github-workflows-ci.yml`

## What CI Runs

On **pull_request** and **push** to `main` (when `lib/`, `test/`, `pubspec.yaml`, or workflow files change):

| Step | Command |
| ---- | ------- |
| Install Flutter | Pinned version via `subosito/flutter-action` |
| Dependencies | `flutter pub get` |
| Analyze | `flutter analyze` |
| Test | `flutter test` |

Optional (enable in workflow when team wants it):

```bash
dart format --output=none --set-exit-if-changed .
```

## Local Pre-Push Checklist

Agents and developers run the **same commands as CI** before push / PR:

```bash
flutter pub get
flutter analyze
flutter test
```

Prefer Dart MCP `analyze_files` and `run_tests` when available.

## Agent Rules

| Agent | CI responsibility |
| ----- | ----------------- |
| `test-engineer` | Tests must pass locally with same commands as CI |
| `pr-creator` | Run analyze + test locally; verify GitHub Actions green after push |
| `task-orchestrator` | Do not skip phase 7 until CI passes (when workflow exists) |

## When CI Fails on a PR

1. Read the failed job log (`gh run view --log-failed` or GitHub UI).
2. Reproduce locally with `flutter analyze` / `flutter test`.
3. Fix the issue via the appropriate specialist agent.
4. Commit with conventional commits (`fix(test): …`, `fix(app): …`, `ci: …`).
5. Push and confirm checks turn green.

## Firebase in CI

- Unit tests use **mocks/fakes** — no real Firebase project required in CI.
- Firestore rules / emulator jobs are optional future additions; not required for the default template.

## Adding CI to a New Repo

1. Copy `.cursor/templates/github-workflows-ci.yml` → `.github/workflows/ci.yml` in the target repo.
2. Adjust `FLUTTER_VERSION` to match your local / team pin.
3. Commit: `ci: add flutter analyze and test workflow`
4. Push and confirm the workflow runs on the PR.

## Scopes for CI Changes

Use type `ci` with scope `ci` or no scope:

```text
ci: add flutter analyze and test workflow
ci: pin Flutter 3.41.x in GitHub Actions
```
