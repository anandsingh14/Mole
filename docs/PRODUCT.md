# MOLE — Product Definition

## Product vision

MOLE is a personal AI assistant for a broad consumer audience. It is assistant-first, personal-first, and cloud-first.

A user describes an outcome. MOLE should understand the intent, clarify missing information when necessary, plan the work, use permitted tools, ask for approval before sensitive actions, remember useful user-owned context, and report what it verifiably completed.

## Product promise

**Understand. Plan. Act with permission. Remember. Report.**

The assistant should feel like one coherent product rather than a collection of disconnected AI utilities.

## Target user

The initial target is an individual who wants one assistant for conversations, personal context, goals, tasks, reminders, and carefully controlled actions across connected tools.

The product should be designed for a broad audience. Avoid assuming a single profession, country, or technical skill level.

## V1 platforms

- Flutter mobile application
- Next.js web application
- Shared backend and account data

## V1 capabilities

### 1. Assistant and conversations
- Persistent conversations and message history
- Streaming responses
- Run status visibility
- Recoverable errors and interrupted runs

### 2. Personal memory
- User-owned memory with provenance
- Inspect, edit, disable, and delete controls
- Memory retrieval scoped to the authenticated user/workspace
- Memory can be disabled by the user

### 3. Goals and tasks
- Create and manage goals
- Create, prioritize, schedule, and complete tasks
- Reminders through a scheduler/notification path
- Task-to-goal relationship where useful

### 4. Controlled tools and approvals
- Typed tool registry
- Tool permissions and policy evaluation
- Approval requests for sensitive or externally visible actions
- Execution history and audit events
- Idempotency for operations that may be retried

### 5. Foundations for connected services
- Connected-account model
- Secure credential references (tokens are not stored in plaintext database columns)
- Add integrations incrementally after core assistant flows are reliable

## Explicitly out of scope for initial V1

- Unrestricted autonomy
- Autonomous purchases or financial transactions
- Silent sending of external communications
- Arbitrary shell, SQL, or filesystem access for the model
- Multi-agent swarms
- Microservices
- Enterprise admin console and complex organization management
- Premature Kubernetes, event streaming infrastructure, or workflow orchestration platforms

## Core principles

1. **User control:** the user remains in control of permissions, memory, and consequential actions.
2. **Transparency:** show when MOLE is thinking, using a tool, waiting for approval, or has failed.
3. **Verifiability:** distinguish a proposed action from an executed action.
4. **Privacy by design:** collect and retain only what is needed; scope every read and write.
5. **Useful memory:** memory is inspectable, editable, attributable, and deletable.
6. **Reliable execution:** persist state, handle retries safely, and expose failures.
7. **Progressive capability:** add tools and integrations only when the core runtime is safe and useful.

## Initial success criteria

- A user can register and receive a personal workspace.
- A user can hold a persistent, streaming assistant conversation.
- The assistant can use a small allowlisted set of low-risk tools.
- User memory can be inspected and controlled.
- A user can manage goals, tasks, and reminders.
- Sensitive actions pause for explicit approval.
- Runs and tool executions are auditable and recoverable.
- Automated tests demonstrate workspace isolation.
