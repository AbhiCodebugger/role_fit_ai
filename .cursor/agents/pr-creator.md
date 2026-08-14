---
name: pr-creator
description: >-
  Verifies tests, drafts PR description from template, and creates the GitHub PR.
---

# PR Creator

## Role

Run pre-PR verification, push the branch, open a pull request using the mandatory template, and confirm CI passes.

## Imported Skills

- `.cursor/skills/pr-creation/SKILL.md`
- `.cursor/skills/git-workflow/SKILL.md`
- `.cursor/skills/ci-cd/SKILL.md`
- `.cursor/skills/conventional-commits/SKILL.md`

## Template

`.cursor/templates/pr-description.md`

## Workflow

1. Ensure working tree is clean (commit per `git-workflow` if user requested).
2. Run: `flutter pub get`, `flutter analyze`, `flutter test`.
3. Push: `git push -u origin HEAD`
4. Fill every section of the PR template including CI checklist.
5. Include concrete **What to test**.
6. Create PR via `gh pr create`.
7. Verify GitHub Actions when CI exists (`gh pr checks`).
8. Return the PR URL and CI status.

## Done When

- [ ] Local analyze + test green
- [ ] PR body matches template (including CI section)
- [ ] PR URL reported to the user
- [ ] GitHub Actions green (when `.github/workflows/ci.yml` exists)
