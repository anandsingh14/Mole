# MOLE — Claude and Cursor Working Agreement

This file is the project-level instruction set for AI coding assistants. Read it before changing code.

## Product context

MOLE is a personal AI assistant. It should understand a user's goal, plan bounded work, use explicitly permitted tools, request approval for sensitive actions, remember user-approved useful context, and report verifiable outcomes.

The V1 product and architecture decisions are documented in:
- `docs/PRODUCT.md`
- `docs/ARCHITECTURE.md`
- `docs/DEVELOPMENT.md`

If a task conflicts with those documents, stop and explain the conflict before changing architecture.

## Locked technical direction

- Flutter mobile client
- Next.js + TypeScript web client
- Python 3.12+ and FastAPI backend
- PostgreSQL + pgvector
- Modular monolith; a separate worker process is allowed
- One LLM provider initially, behind a small provider adapter
- Explicit tool registry, policy checks, approvals, and audit trail
- Versioned API under `/api/v1`

Do not introduce microservices, multi-agent orchestration, Kubernetes, Redis, LangGraph, Temporal, or other infrastructure without a concrete requirement and an ADR.

## Non-negotiable engineering rules

1. **Inspect before editing.** Read the relevant code, tests, and docs. Do not assume files or architecture exist.
2. **Small vertical changes.** Implement one coherent slice at a time. Avoid generating the entire product in one change.
3. **Security is enforced in code.** Prompts are not authorization. Every service and tool must validate identity, workspace membership, permissions, and input.
4. **Workspace isolation.** Never trust a client-supplied workspace ID by itself. Verify membership and role on every protected operation.
5. **Treat model output as untrusted.** Parse and validate structured output. Apply tool allowlists, schemas, limits, timeouts, and policy checks.
6. **Approval before sensitive effects.** External messages, account changes, destructive actions, financial actions, and other sensitive operations require explicit user approval.
7. **No false success.** Never tell a user an operation succeeded unless the underlying tool returned a verifiable success and the result was persisted.
8. **Memory belongs to the user.** Memory must have provenance and lifecycle controls. Users must be able to inspect, correct, disable, and delete it.
9. **Scope retrieval before ranking.** Workspace and user authorization filters must be applied before vector similarity results are exposed.
10. **Persist execution state.** Runs and tool executions need explicit states, idempotency where appropriate, and recoverable failure handling.
11. **No secrets in source.** Use environment variables locally and a secret manager in deployed environments. Never log credentials or sensitive payloads.
12. **Tests accompany behavior.** Add unit and integration tests for new behavior, especially authorization, policy, state transitions, and failure paths.
13. **Migrations are deliberate.** Use Alembic migrations; do not mutate production schemas outside migrations.
14. **Keep dependencies lean.** Add a dependency only when the task needs it. Explain why in the change summary.

## Implementation workflow

For each task:
1. State the intended behavior and acceptance criteria briefly.
2. Inspect the existing implementation and identify the smallest safe change.
3. Implement the change without unrelated refactoring.
4. Add or update tests.
5. Run relevant formatting, linting, type checks, and tests.
6. Review the diff for security, data leakage, accidental scope expansion, and generated noise.
7. Report files changed, commands run, results, and known limitations.

If a command cannot be run in the current environment, say so. Never claim tests passed if they were not executed.

## Code quality

- Prefer explicit types and clear domain names.
- Keep HTTP handlers thin; put business rules in application services.
- Keep provider-specific code behind adapters.
- Keep tool implementations separate from the agent loop.
- Avoid hidden side effects in constructors and import-time code.
- Use UTC for persisted timestamps.
- Use UUID identifiers for externally addressable records.
- Make state transitions explicit and validated.

## AI assistant behavior

- Do not give the model direct database access.
- Do not allow arbitrary shell, SQL, filesystem, or network access from the model.
- Tool calls must be registered, typed, permission-checked, bounded, and audited.
- Limit tool iterations and execution time.
- Separate model reasoning/proposals from tool execution.
- Make approval requests describe the exact action and its material parameters.
- Record enough provenance to explain where a memory or answer came from.

## Git workflow

- Use focused commits with conventional prefixes where practical: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`.
- Do not force-push or rewrite shared history.
- Do not commit secrets, generated build output, local databases, or user data.
- Do not add a license or change repository visibility without explicit direction.

## Required completion report

At the end of every coding task, provide:
- What changed
- Why it changed
- Tests and checks actually run
- Any failures or checks not run
- Follow-up risks or decisions
