# role_fit_ai

Applicant Tracking System for recruiters: define a role (title / experience / JD), upload candidate CVs, and get LLM-ranked shortlists via Firebase AI.

## Stack

| Area | Choice |
|------|--------|
| Architecture | Clean Architecture (`lib/src/features/`) |
| State | Riverpod (manual providers) |
| Navigation | go_router |
| Backend | Firebase (Auth, Firestore, Storage) |
| Networking | Dio |
| Local storage | Hive, SharedPreferences, Secure storage |
| UI | Material 3, ScreenUtil, easy_localization (en, fr) |

See [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md), [DESIGN.md](DESIGN.md), and [SETUP.md](SETUP.md).

## Getting started

```bash
flutter pub get
flutter run
```

Platform keys, native Firebase files, and env setup: **[SETUP.md](SETUP.md)**.

## Agent workflow (Cursor)

Project AI guidance lives under `.cursor/`:

| Path | Purpose |
|------|---------|
| `AGENTS.md` / `CLAUDE.md` | Stack rules and hard limits |
| `.cursor/agents/` | Specialist agents (orchestrator, flutter, firebase, tests, docs, PR) |
| `.cursor/skills/` | How-to skills (Riverpod, Clean Arch, go_router, Firebase, git, CI) |
| `.cursor/rules/` | Always-on / path-scoped conventions |
| `.cursor/templates/` | Feature/screen/PR doc templates |

Phases 0–7 are defined in `.cursor/agents/task-orchestrator.md`. Prefer matching agents and skills before implementing.

## Verify

```bash
flutter analyze
flutter test
```
