---
name: code-quality-principles
description: >-
  Baseline SOLID, DRY, YAGNI, and fail-fast principles, plus strategy for
  handling subpar existing code. Use for all implementation and reviews.
---

# Code Quality Principles

**Write pragmatic, SOLID, and DRY clean code by default.**

- **SOLID** — Single responsibility, dependency inversion, clean separation of concerns.
- **DRY** — One source of truth for shared concepts (constants, mappers, use cases).
- **YAGNI** — No speculative abstractions; three similar lines beat a premature framework.
- **Fail Fast** — Validate at boundaries (UI input, Firebase payloads); surface errors instead of silent defaults that hide bugs.

## Handling Subpar Existing Code

1. **Refactor or improve** — Preferred when scope is reasonable.
2. **Anti-corruption layer** — Isolate bad code behind a clean interface.
3. **Continue as-is** — Last resort; flag in the implementation summary.
