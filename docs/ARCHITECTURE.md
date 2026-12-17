# MOLE — V1 Architecture

## 1. Architecture decision

Build a **modular monolith** with independently runnable client applications and a worker process that shares backend domain code.

Do not split into microservices in V1. Module boundaries should be explicit so that extraction remains possible if real scale or team constraints later justify it.

## 2. System context

```mermaid
flowchart TB
  U[User]
  subgraph Clients
    M[Flutter Mobile]
    W[Next.js Web]
  end
  subgraph Backend
    API[FastAPI API]
    AUTH[Identity and Workspace]
    CHAT[Conversation Service]
    AGENT[Agent Runtime]
    TOOLS[Tool Registry and Policy]
    MEM[Memory Service]
    TASKS[Goals and Tasks]
    APPROVAL[Approval Service]
    WORKER[Worker and Scheduler]
  end
  DB[(PostgreSQL + pgvector)]
  LLM[LLM Provider Adapter]
  EXT[Approved External Tools]
  U --> M
  U --> W
  M --> API
  W --> API
  API --> AUTH
  API --> CHAT
  API --> AGENT
  API --> MEM
  API --> TASKS
  API --> APPROVAL
  AGENT --> LLM
  AGENT --> TOOLS
  TOOLS --> EXT
  AUTH --> DB
  CHAT --> DB
  AGENT --> DB
  MEM --> DB
  TASKS --> DB
  APPROVAL --> DB
  WORKER --> DB
```

## 3. Technology baseline

| Layer | Initial choice |
|---|---|
| Mobile | Flutter, Dart |
| Web | Next.js, TypeScript |
| Backend | Python 3.12+, FastAPI, Pydantic |
| Persistence | PostgreSQL |
| Vector retrieval | pgvector |
| ORM/migrations | SQLAlchemy 2.x, Alembic |
| Backend tests | Pytest |
| Python quality | Ruff, type checking |
| Mobile state/routing | Riverpod, go_router (confirm during app scaffold) |
| Streaming | Server-Sent Events (SSE) |
| Local environment | Docker Compose |
| Model access | Narrow provider adapter; one provider initially |

Exact dependency versions should be pinned when the relevant application scaffold is created.

## 4. Backend module boundaries

Suggested modules under `backend/app/modules/`:

- `identity`: users, authentication, sessions
- `workspaces`: personal workspace, membership, authorization
- `conversations`: conversations and messages
- `agent_runtime`: run orchestration, context assembly, model loop
- `llm`: provider interface and provider implementation
- `tools`: tool contracts, registry, implementations
- `policies`: permission checks, risk classification, approval rules
- `approvals`: approval request lifecycle
- `memory`: memory lifecycle, provenance, embedding and retrieval
- `goals`: goal management
- `tasks`: task management and scheduling
- `audit`: audit events
- `integrations`: connected account and provider boundaries

HTTP routers should remain thin. Domain rules belong in services/use cases, not route handlers or prompts.

## 5. Agent execution flow

```mermaid
sequenceDiagram
  participant C as Client
  participant API as FastAPI
  participant A as Agent Runtime
  participant DB as PostgreSQL
  participant L as Model Provider
  participant P as Policy Engine
  participant T as Tool

  C->>API: Send message + client_request_id
  API->>DB: Persist user message and run
  API->>A: Start bounded run
  A->>DB: Load authorized conversation and memory
  A->>L: Request response/tool proposal
  L-->>A: Text or structured tool call
  A->>P: Evaluate tool, user, workspace, risk
  alt Approval required
    P-->>A: Require approval
    A->>DB: Persist approval request
    A-->>C: approval.required
  else Allowed
    P-->>A: Allowed
    A->>T: Execute validated tool
    T-->>A: Structured result
    A->>DB: Persist tool execution and audit event
    A->>L: Continue with tool result
    L-->>A: Final response
    A-->>C: run.completed
  end
```

### Runtime requirements

- Bounded model/tool iteration count and execution time
- Typed model/tool request and response schemas
- Tool allowlist and per-tool permission policy
- Explicit run and tool-execution state machines
- Persisted events/results and safe retry behavior
- No direct model access to SQL or unrestricted system resources
- No claim of success without a successful tool result and persistence

## 6. Data model (logical)

Core entities:

- `users`: account identity and status
- `user_settings`: locale, timezone, memory preference, notification preferences
- `workspaces`: personal workspace in V1; organization type reserved for later
- `workspace_members`: membership and role
- `conversations`: workspace-scoped conversation
- `messages`: ordered conversation messages
- `memories`: user/workspace-scoped memory, type, content, embedding, confidence, provenance, status, expiry
- `memory_sources`: provenance links
- `memory_feedback`: user correction/feedback
- `goals`: desired outcomes
- `tasks`: actionable work, optional goal relationship
- `task_steps`: ordered task steps
- `agent_runs`: execution lifecycle, model metadata, errors
- `tool_executions`: validated inputs, outputs, status, approval link, idempotency key
- `approval_requests`: exact proposed action, digest, status, expiry, resolution
- `audit_events`: actor, action, resource, metadata, timestamp
- `connected_accounts`: provider identity, scopes, credential reference, status

### Data constraints

- UUID primary keys for externally addressable entities.
- UTC timestamps.
- Foreign keys and explicit delete behavior.
- Unique `(workspace_id, user_id)` membership.
- Unique `(conversation_id, sequence_number)` message ordering.
- Index all common foreign-key and status/time query paths.
- Use JSONB only for genuinely variable metadata, not core relational fields.
- Keep encrypted OAuth secrets in a secret store; persist references and metadata only.
- Apply authorization filters before vector similarity retrieval.

## 7. Tenant and workspace isolation

Workspace IDs are not authorization tokens.

For every protected operation:
1. Authenticate the user.
2. Load the requested workspace.
3. Verify active membership and role.
4. Scope the resource query by authorized workspace and applicable owner.
5. Apply the same scope to memory and vector retrieval.
6. Test cross-workspace access denial.

Application-layer authorization is mandatory. PostgreSQL row-level security may be added as defense in depth once connection/session context is designed and tested. Never rely on RLS alone without integration tests.

## 8. API outline

All endpoints are versioned under `/api/v1`.

- Auth: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `GET/PATCH /users/me`
- Workspaces: `GET /workspaces`, `GET /workspaces/{id}`
- Conversations: `POST/GET /conversations`, `GET/DELETE /conversations/{id}`
- Messages: `POST /conversations/{id}/messages`, `GET /conversations/{id}/messages`
- Memory: `GET /memories`, `GET/PATCH/DELETE /memories/{id}`, `POST /memories/search`
- Goals and tasks: CRUD endpoints plus task completion
- Approvals: list, detail, approve, reject

Chat request should include a client-generated idempotency key, e.g. `client_request_id`, alongside content and attachments metadata.

### SSE event vocabulary

- `run.started`
- `message.delta`
- `tool.started`
- `tool.completed`
- `approval.required`
- `run.completed`
- `run.failed`

Persist authoritative run state independently of the streaming connection. Clients must be able to recover status after reconnecting.

## 9. Client architecture

### Flutter

Feature-first organization:

```text
apps/mobile/lib/
├── app/
├── core/
│   ├── network/
│   ├── errors/
│   ├── storage/
│   ├── notifications/
│   └── widgets/
└── features/
    ├── auth/
    ├── chat/
    ├── tasks/
    ├── goals/
    ├── memory/
    ├── approvals/
    └── settings/
```

Keep data, domain, and presentation responsibilities separate within features. DTOs and API clients belong in data; use cases and domain entities in domain; widgets and view state in presentation.

### Next.js

Use TypeScript and feature-oriented modules. Keep server-side authorization and API boundaries explicit. Never expose model provider secrets or privileged backend credentials to the browser.

## 10. Security and privacy baseline

- Secure password/session handling and rate limits
- Strict input validation and request size limits
- Workspace membership authorization on every resource operation
- Secrets manager for provider credentials and OAuth tokens
- Redaction of secrets and sensitive data from logs
- Tool timeouts, output limits, allowlists, and audit records
- Explicit approval for sensitive/external side effects
- Memory provenance, retention, correction, disable, and deletion
- Dependency scanning and secure CI defaults
- Backups and restore verification before production launch

## 11. Deferred architecture decisions

Do not choose these prematurely:
- Cloud hosting provider and deployment topology
- LLM vendor/model
- Redis or another cache/queue
- LangGraph or other orchestration framework
- Temporal or durable workflow engine
- Object storage provider
- Push notification provider

Introduce each only with a documented requirement, trade-off, and migration plan.
