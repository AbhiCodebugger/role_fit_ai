---
name: pr-creation
description: >-
  Pull request verification and description format for Flutter + Firebase
  client projects. Use when creating or drafting a PR.
---

# Pull Request Creation

## Pre-PR Verification

1. `flutter pub get`
2. `flutter analyze`
3. `flutter test`
4. Fix failures; conventional commits; re-run until green
5. Push and open the PR

Prefer Dart MCP analyze/test tools when available.

## Description

**Mandatory:** `.cursor/templates/pr-description.md`. Fill every section; use `N/A` when not applicable.

Include **What to test** with step-by-step manual instructions.

## Creation

```bash
git push -u origin HEAD

gh pr create --title "{type}({scope}): {description}" --body "$(cat <<'EOF'
<filled template>
EOF
)"
```

## Anti-Patterns

- Freeform PR bodies that omit “What to test”
- Opening PRs with failing analyze/tests
