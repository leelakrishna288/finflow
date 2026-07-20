# Contributing to FinFlow

This document is binding for all contributions, including the maintainer's own.
The discipline itself is part of what this repository demonstrates.

## Branch strategy — trunk-based

- `main` is protected: CI must pass, changes land via PR only.
- Short-lived branches, deleted after merge:
  - `feat/<scope>-<short-desc>` — e.g. `feat/payment-outbox`
  - `fix/<scope>-<short-desc>`
  - `docs/<short-desc>`
  - `chore/<short-desc>`
- No gitflow. Long-lived develop/release branches add overhead without benefit
  for a continuously delivered service; see `docs/decision-log.md`.

## Commits — Conventional Commits, atomic

Format: `type(scope): imperative summary`

- Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `ci`
- Scope = module: `payment`, `fraud`, `identity`, `gateway`, `notification`,
  `ai`, `mcp`, `frontend`, `infra`, `docs`
- One logical change per commit. Every commit must compile and pass tests.
- Body (when needed): the *why*, not the *what*.

Examples:

```
feat(payment): add idempotent payment initiation with outbox write
fix(fraud): make velocity window resilient to Redis restarts
docs(adr): record ADR-005 double-entry ledger and money handling
```

## Pull requests

Self-review is mandatory even for the maintainer. The PR checklist
(`.github/pull_request_template.md`) requires:

- [ ] Compiles; all tests pass locally
- [ ] New behavior covered by tests
- [ ] Docs updated (`progress.md` always; ADR if the change is architectural)
- [ ] `CHANGELOG.md` updated for user-visible changes
- [ ] No secrets, no TODOs, no commented-out code

## Code standards

- **Java:** Java 21, Spotless (google-java-format) + Checkstyle enforced in CI.
  Hexagonal packaging per `docs/architecture.md`. `BigDecimal` for money,
  never floating point. Records for DTOs/events; Lombok only where records
  cannot serve (JPA entities).
- **Python:** 3.12, `uv`-managed, `ruff` (lint + format) and `mypy --strict`
  enforced in CI. Pydantic models at every boundary.
- **TypeScript:** strict mode, ESLint, no `any` without justification comment.
- **Shared library rule:** `backend/common-lib` may contain event contracts,
  error model, and correlation utilities ONLY. Entities, business logic, or
  general utils in a shared lib are grounds for PR rejection — shared code is
  the primary microservice coupling trap.

## Versioning & releases

Semantic Versioning. Milestone tags map to build phases (see README build
status table). `CHANGELOG.md` follows Keep a Changelog.

## Local setup

See `docs/developer-guide.md`. TL;DR: `./scripts/dev-up.sh`.
