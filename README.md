# MOLE

**Your personal AI assistant — built to understand, plan, act with permission, and remember what matters.**

MOLE is an assistant-first, personal-first, cloud-first AI product. A user describes an outcome; MOLE helps understand the request, plan the work, use explicitly permitted tools, request approval for sensitive actions, preserve useful user-owned memory, and report what it actually completed.

> Product principle: useful agency with user control. MOLE must be capable, transparent, permission-aware, and verifiable.

## Product status

This repository starts the MOLE V1 foundation. The initial delivery is a modular monolith, not a microservices platform.

### V1 targets

- Flutter mobile application
- Next.js web application
- Python + FastAPI backend
- PostgreSQL with pgvector for scoped memory retrieval
- Provider-neutral LLM adapter, initially backed by one provider
- Controlled tool registry and explicit approval gates
- Conversations, editable memory, goals, tasks, and reminders
- Durable run records, audit events, and workspace isolation

### Not in the initial V1

- Unrestricted autonomous execution
- Autonomous purchases or other high-impact actions
- Multi-agent swarms
- Microservices
- Enterprise administration features
- Premature infrastructure such as Kubernetes, Redis, or a workflow platform before a demonstrated need

## Repository layout

```text
mole/
├── apps/
│   ├── mobile/          # Flutter client
│   └── web/             # Next.js client
├── backend/             # FastAPI modular monolith
├── docs/                # Product, architecture, decisions, and delivery docs
├── infra/               # Local and deployment infrastructure
├── scripts/             # Developer and maintenance scripts
├── .github/             # CI and repository automation
├── .gitignore
├── .editorconfig
├── CLAUDE.md            # Working agreement for Claude and Cursor
└── README.md
```

## Architecture at a glance

- **Clients:** Flutter mobile and Next.js web.
- **API:** FastAPI with versioned HTTP endpoints and server-sent events (SSE) for chat streaming.
- **Agent runtime:** context assembly, model adapter, bounded execution loop, tool registry, policy checks, and approval workflow.
- **Persistence:** PostgreSQL; pgvector for embeddings; object storage can be added when file workflows require it.
- **Background work:** a separate worker/scheduler process using the same backend codebase and database.
- **Governance:** workspace membership checks, scoped data access, approval requests, and append-only audit events.

See [Architecture](docs/ARCHITECTURE.md), [Product definition](docs/PRODUCT.md), and [Development guide](docs/DEVELOPMENT.md).

## Local development

The exact setup commands will be added with Sprint 0 implementation. The intended local stack is:

- Python 3.12+
- Node.js LTS
- Flutter stable
- Docker Compose
- PostgreSQL with pgvector

Do not commit secrets, local environment files, access tokens, model keys, or production data.

## Working principles

1. Keep the backend a modular monolith until measured constraints justify a split.
2. Treat model output as untrusted input; validate all tool arguments.
3. Enforce authorization in application services, not in prompts.
4. Scope workspace data before retrieval, including vector search.
5. Require explicit approval for sensitive or externally visible actions.
6. Persist run state and tool outcomes; never claim an action succeeded without a verified result.
7. Make memory inspectable, editable, and deletable by its owner.
8. Prefer small, tested, reviewable changes over large generated code dumps.

## Project plan

The first milestone is **Sprint 0: repository, local environment, database, identity, and workspace isolation**. See [Development](docs/DEVELOPMENT.md) for the sequence and acceptance criteria.

## License

The repository is currently private. No open-source license is granted at this stage; repository access is private and controlled by the owner.
