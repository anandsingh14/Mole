# MOLE — Initial Data Model

This document describes the logical V1 schema. It is a starting point for implementation, not a substitute for reviewing constraints and migrations against actual access patterns.

## Entity relationship overview

```mermaid
erDiagram
  USERS ||--|| USER_SETTINGS : has
  USERS ||--o{ WORKSPACE_MEMBERS : joins
  WORKSPACES ||--o{ WORKSPACE_MEMBERS : contains
  WORKSPACES ||--o{ CONVERSATIONS : owns
  CONVERSATIONS ||--o{ MESSAGES : contains
  WORKSPACES ||--o{ MEMORIES : scopes
  USERS ||--o{ MEMORIES : owns
  MEMORIES ||--o{ MEMORY_SOURCES : sourced_by
  MEMORIES ||--o{ MEMORY_FEEDBACK : receives
  WORKSPACES ||--o{ GOALS : scopes
  GOALS ||--o{ TASKS : groups
  TASKS ||--o{ TASK_STEPS : contains
  WORKSPACES ||--o{ AGENT_RUNS : scopes
  CONVERSATIONS ||--o{ AGENT_RUNS : triggers
  AGENT_RUNS ||--o{ TOOL_EXECUTIONS : invokes
  TOOL_EXECUTIONS ||--o| APPROVAL_REQUESTS : may_require
  WORKSPACES ||--o{ AUDIT_EVENTS : records
  WORKSPACES ||--o{ CONNECTED_ACCOUNTS : connects

  USERS {
    uuid id PK
    text email UK
    text display_name
    text status
    timestamptz created_at
    timestamptz updated_at
  }
  USER_SETTINGS {
    uuid user_id PK,FK
    text language
    text timezone
    boolean memory_enabled
    jsonb notification_preferences
    timestamptz updated_at
  }
  WORKSPACES {
    uuid id PK
    text name
    text type
    uuid owner_user_id FK
    timestamptz created_at
  }
  WORKSPACE_MEMBERS {
    uuid id PK
    uuid workspace_id FK
    uuid user_id FK
    text role
    text status
    timestamptz created_at
  }
  CONVERSATIONS {
    uuid id PK
    uuid workspace_id FK
    uuid created_by FK
    text title
    text status
    timestamptz created_at
    timestamptz updated_at
  }
  MESSAGES {
    uuid id PK
    uuid conversation_id FK
    text role
    text content
    jsonb metadata
    integer sequence_number
    timestamptz created_at
  }
  MEMORIES {
    uuid id PK
    uuid workspace_id FK
    uuid user_id FK
    text memory_type
    text content
    vector embedding
    numeric confidence
    text source_type
    uuid source_id
    text status
    timestamptz expires_at
    timestamptz created_at
    timestamptz updated_at
  }
  MEMORY_SOURCES {
    uuid id PK
    uuid memory_id FK
    text source_type
    uuid source_id
    jsonb metadata
    timestamptz created_at
  }
  MEMORY_FEEDBACK {
    uuid id PK
    uuid memory_id FK
    uuid user_id FK
    text feedback_type
    text note
    timestamptz created_at
  }
  GOALS {
    uuid id PK
    uuid workspace_id FK
    uuid user_id FK
    text title
    text description
    date target_date
    text status
    timestamptz created_at
    timestamptz updated_at
  }
  TASKS {
    uuid id PK
    uuid workspace_id FK
    uuid goal_id FK
    uuid created_by FK
    text title
    text description
    text status
    text priority
    timestamptz due_at
    timestamptz scheduled_at
    timestamptz created_at
    timestamptz updated_at
  }
  TASK_STEPS {
    uuid id PK
    uuid task_id FK
    integer sequence
    text description
    text status
    jsonb result
  }
  AGENT_RUNS {
    uuid id PK
    uuid workspace_id FK
    uuid conversation_id FK
    uuid task_id FK
    text status
    text model_provider
    text model_name
    timestamptz started_at
    timestamptz completed_at
    jsonb error
  }
  TOOL_EXECUTIONS {
    uuid id PK
    uuid agent_run_id FK
    text skill_id
    jsonb input
    jsonb output
    text status
    uuid approval_id
    text idempotency_key
    timestamptz created_at
    timestamptz updated_at
  }
  APPROVAL_REQUESTS {
    uuid id PK
    uuid workspace_id FK
    uuid user_id FK
    uuid tool_execution_id FK
    text action_digest
    text status
    timestamptz expires_at
    timestamptz resolved_at
  }
  AUDIT_EVENTS {
    uuid id PK
    uuid workspace_id FK
    uuid actor_user_id FK
    text action
    text resource_type
    uuid resource_id
    jsonb metadata
    timestamptz created_at
  }
  CONNECTED_ACCOUNTS {
    uuid id PK
    uuid workspace_id FK
    uuid user_id FK
    text provider
    text external_account_id
    jsonb scopes
    text credential_reference
    text status
    timestamptz created_at
  }
```

## Table rules and implementation notes

### users
- Unique normalized email.
- Authentication credentials/session material should be handled using a secure authentication design; do not store plaintext passwords.
- Status should support disabled/suspended accounts.

### user_settings
- One-to-one with users.
- Store timezone as an IANA timezone identifier.
- Notification preferences are user configuration, not authorization policy.

### workspaces and workspace_members
- V1 creates a personal workspace for each user.
- Reserve workspace type values for future organization workspaces without implementing organization administration now.
- Unique constraint: `(workspace_id, user_id)`.
- Every workspace resource operation must verify active membership and role.

### conversations and messages
- Conversation belongs to one workspace.
- Message ordering constraint: unique `(conversation_id, sequence_number)`.
- Role must be constrained to supported application roles; tool calls/results should use explicit structured message metadata or related execution records.
- Avoid storing unbounded provider payloads in message metadata.

### memories, memory_sources, memory_feedback
- Memory must have an owner and workspace scope.
- Store provenance, confidence, status, and optional expiry.
- Embeddings must be generated by a configured embedding adapter; do not assume chat model embeddings are compatible.
- Apply workspace and owner filters before vector ranking.
- Memory disablement must prevent retrieval and new memory writes according to the user's setting.
- Deletion must cover associated provenance and embeddings according to retention policy.

### goals, tasks, task_steps
- A task may have no goal.
- Ensure goal and task workspace scopes match when a task references a goal.
- Store all scheduled timestamps in UTC; use user timezone for display and interpretation.
- Task state transitions should be validated in domain services.

### agent_runs and tool_executions
- Runs must be persisted before execution begins.
- Store model provider/name for auditability, not provider secrets.
- Tool input/output should be redacted and size-limited before persistence.
- Use idempotency keys for retriable side effects.
- Define explicit status enums and legal transitions.
- Avoid cascading deletion of audit history.

### approval_requests
- Approval must bind to an immutable description/digest of the exact action and parameters being approved.
- Any material change to the action invalidates the prior approval.
- Enforce expiry and one-time resolution.
- The execution path must independently verify approval; a model-provided claim is never sufficient.

### audit_events
- Append-only from application behavior.
- Record actor, action, resource, workspace, and safe metadata.
- Do not store secrets or unnecessary personal content in audit metadata.

### connected_accounts
- Store OAuth scopes and provider identity metadata.
- `credential_reference` points to encrypted secret storage.
- Never store raw access or refresh tokens in plaintext PostgreSQL columns.

## Recommended indexes and constraints

At minimum, evaluate:

- `users(email)` unique
- `workspace_members(workspace_id, user_id)` unique
- `workspace_members(user_id, status)`
- `conversations(workspace_id, created_at DESC)`
- `messages(conversation_id, sequence_number)` unique
- `memories(workspace_id, user_id, status)`
- `goals(workspace_id, user_id, status)`
- `tasks(workspace_id, status, due_at)`
- `task_steps(task_id, sequence)` unique
- `agent_runs(workspace_id, status, started_at DESC)`
- `tool_executions(agent_run_id, status)`
- `tool_executions(idempotency_key)` unique where non-null, with appropriate scope
- `approval_requests(workspace_id, user_id, status, expires_at)`
- `audit_events(workspace_id, created_at DESC)`
- `connected_accounts(workspace_id, user_id, provider)`

Choose vector index type and parameters only after embedding dimensions, dataset size, filtering strategy, and recall/latency targets are known.

## Migration discipline

- Create all schema changes through Alembic.
- Review generated migrations manually.
- Test migrations from an empty database and from the prior released schema.
- Use explicit foreign-key delete behavior.
- Avoid destructive migrations without a backup and a reversible rollout plan.
