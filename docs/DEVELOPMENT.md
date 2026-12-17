# MOLE — Development Guide

## Working cadence

The initial plan assumes approximately **18 hours per week** alongside full-time work. It is a roadmap, not a promise that every milestone will take exactly the stated time. Quality, security, and learning take priority over calendar speed.

## 24-week delivery outline

| Phase | Weeks | Outcome |
|---|---:|---|
| Sprint 0 | 1–2 | Repository, local environment, database, identity, workspace isolation |
| Sprint 1 | 3–4 | Model adapter, persistent chat, streaming, basic bounded runtime |
| Sprint 2 | 5–6 | Memory lifecycle, provenance, retrieval and user controls |
| Sprint 3 | 7–8 | Goals, tasks, reminders |
| Sprint 4 | 9–10 | Approval workflows, audit, run recovery |
| Sprint 5 | 11–12 | Client integration, end-to-end flows, initial deployment |
| Hardening | 13–16 | Reliability, security, observability, accessibility |
| Controlled expansion | 17–20 | Carefully selected integrations and document/research workflows |
| V1 release | 21–24 | Beta feedback, bug fixes, performance, release readiness |

## Sprint 0 — repository and foundations

### Work items

1. Confirm repository structure and project conventions.
2. Add backend FastAPI skeleton and health endpoint.
3. Add Next.js web skeleton.
4. Add Flutter application skeleton.
5. Add Docker Compose with PostgreSQL + pgvector.
6. Configure SQLAlchemy and Alembic.
7. Create initial schema for users, settings, workspaces, and workspace members.
8. Implement registration/login/session foundation.
9. Create a personal workspace when an account is created.
10. Add authorization service and cross-workspace isolation tests.
11. Add CI for formatting, linting, type checks, and tests.
12. Document local setup and environment variables.

### Sprint 0 acceptance criteria

- A developer can clone the repository and follow documented setup steps.
- Local dependencies start reproducibly.
- Backend, web, and mobile app scaffolds run.
- Database migrations apply from an empty database.
- A user can register and receives a personal workspace.
- Workspace membership is checked by protected backend operations.
- Automated tests prove that one user cannot read another user's private workspace data.
- No secrets are committed.

## Suggested repository structure

```text
mole/
├── apps/
│   ├── mobile/
│   └── web/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   └── modules/
│   ├── migrations/
│   └── tests/
├── docs/
├── infra/
│   └── docker/
├── scripts/
├── .github/
│   └── workflows/
├── .editorconfig
├── .gitignore
├── CLAUDE.md
└── README.md
```

## Recommended backend baseline

- Python 3.12+
- FastAPI
- Pydantic
- SQLAlchemy 2.x
- Alembic
- Pytest
- Ruff
- PostgreSQL with pgvector

Keep dependency versions pinned. Avoid adding a framework simply because it is popular.

## Local environment

Use Docker Compose for PostgreSQL and supporting local services. Keep application processes runnable directly from their own toolchains during early development.

Maintain:
- `.env.example` with placeholder names only
- local `.env` ignored by Git
- documented migration commands
- deterministic seed data for development only
- separate test database/schema

Never put real API keys or credentials in example files.

## Test strategy

### Backend
- Unit tests for domain services and state transitions
- API integration tests
- Authorization and workspace isolation tests
- Tool policy and approval tests
- Migration tests
- Run recovery and idempotency tests

### Flutter
- Unit tests for state and domain logic
- Widget tests for primary flows
- API contract and error-state tests

### Web
- Type checks and lint
- Component tests for critical UI
- End-to-end tests for account and assistant workflows

### Cross-cutting
- No secrets in logs
- No cross-workspace reads
- No tool execution outside policy
- Approval cannot be bypassed by model output
- Failed tools do not produce success claims

## Definition of done

A task is complete only when:
- Acceptance criteria are met.
- Relevant tests are added and run.
- Formatting, lint, and type checks pass where configured.
- Authorization and failure behavior are covered.
- Documentation is updated where behavior or setup changed.
- The diff contains no unrelated changes or secrets.
- The implementation summary states exactly what was and was not verified.

## Day 1 sequence

1. Clone the repository and inspect its current state.
2. Read `README.md`, `CLAUDE.md`, and the architecture documents.
3. Create the top-level app/backend/infra skeleton without generating business logic prematurely.
4. Choose and record the initial Python, Node, Flutter, and Docker versions.
5. Add a minimal FastAPI health endpoint and a test.
6. Confirm the test runs locally and in CI.
7. Commit the smallest working foundation.

Do not start by generating the entire agent, database, mobile app, and web app in one prompt. Build and verify one vertical slice at a time.
