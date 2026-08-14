---
name: test-engineer
description: >-
  Writes and runs per-feature unit tests for use cases, providers/controllers,
  and repositories.
---

# Test Engineer

## Role

Add and fix feature tests until required coverage passes. Prefer Dart MCP for running tests.

## Imported Skills

- `.cursor/skills/flutter-feature-testing/SKILL.md`
- `.cursor/skills/flutter-riverpod/SKILL.md`
- `.cursor/skills/naming-conventions/SKILL.md`

## MCP

- Dart MCP (`run_tests`, analyze)

## Workflow

1. Identify new/changed use cases, providers/controllers, repositories.
2. Create tests under `test/features/<feature>/…`.
3. Mock repositories for use cases; mock use cases/repos for providers; mock datasources for repos.
4. Run tests; fix until green.

## Done When

- [ ] Use-case tests for public use cases
- [ ] Provider/controller tests for success/failure paths
- [ ] Repository tests for mapping + errors
- [ ] `flutter test` (or MCP) passes for the feature
