# MCP Setup

## Required

### Dart MCP

Enable the Dart/Flutter MCP server so agents can analyze code and run tests.

Prefer MCP test/analyze tools over ad-hoc shell when available.

### Firebase MCP

Optional but useful for project/config/rules lookup. Does **not** replace writing Flutter datasources.

## Optional

- **GitHub** — used by `pr-creator` via `gh` CLI (and optional GitHub MCP)

## Explicitly Not Used

- ClickUp MCP
- Cloud Functions–centric backends
- MongoDB MCP

## Smoke Test Checklist

1. Confirm `AGENTS.md` / `CLAUDE.md` are visible to the agent.
2. Confirm `.cursor/rules/*.mdc` appear in Cursor project rules.
3. Ask: *“As flow-researcher, plan a dummy login feature using Clean Architecture.”*
   - Expect `lib/src/features/auth/{presentation,domain,data}`
   - Expect docs under `docs/flows/`
   - Expect Firebase confined to `data/` / `services/`
4. Ask the agent to open `.cursor/skills/flutter-riverpod/SKILL.md` and summarize provider rules.
5. Verify Dart MCP: analyze a Dart file or run a trivial test.

If skills do not auto-discover, invoke by path: “Read `.cursor/skills/…/SKILL.md` first.”
