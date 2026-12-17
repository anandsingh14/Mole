# ADR 0001: Modular monolith for MOLE V1

- **Status:** Accepted
- **Date:** 2026-12-17

## Context

MOLE V1 is being built by a small team/individual with limited weekly development time. It needs clear domain boundaries, reliable execution, workspace isolation, and the ability to evolve without introducing operational overhead too early.

## Decision

Use a Python FastAPI modular monolith for backend application and domain logic. Run background jobs in a separate worker/scheduler process that imports the same application modules and shares the database. Keep Flutter and Next.js as separate clients.

## Consequences

### Positive
- One deployable backend codebase and simpler local development.
- Shared domain logic and transaction boundaries.
- Easier end-to-end testing and refactoring while product boundaries are still changing.
- Modules can be extracted later if real scaling or team ownership requires it.

### Negative
- Requires discipline to prevent modules from importing each other's internals.
- API, worker, and background processing share release lifecycle initially.
- A poorly structured monolith can become tightly coupled.

## Guardrails

- Define module ownership and public service interfaces.
- Keep routers thin.
- Avoid cross-module database access that bypasses service boundaries.
- Do not add microservices without an ADR supported by measured constraints.
