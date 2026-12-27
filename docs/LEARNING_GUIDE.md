# Learning guide

Use your React experience as a starting point. For each [ticket](BACKLOG.md), predict what happens, run a check and explain any difference. Keep a short record of the decision, a failure you reproduced and the evidence that convinced you.

## Phase 1 exercises

| Tickets | Concept and exercise | Interview question |
| --- | --- | --- |
| IIQ-001 | Trace a payment acknowledgement from a button to a database transaction and back to another screen. Identify who owns each decision. | Why must the server check a transition even if the button is disabled? |
| IIQ-002 | pnpm links local packages. Turbo schedules work across those packages. Draw both graphs and change one input to predict a cache miss. | What can go wrong when a build reads an undeclared environment variable? |
| IIQ-003 | Narrow an unknown JSON value before reading its fields. Compare a type assertion with a real check. | Which TypeScript guarantees survive compilation? |
| IIQ-004 | Follow a request through Express middleware. Exercise the app in a test without starting the normal listener. | Why separate app construction and server startup? |
| IIQ-005, IIQ-006 | Compare server rendering with a native bundle. Identify code that assumes a browser or a Node runtime. | What can web and mobile share safely? |
| IIQ-007 | A contract defines permitted data at a boundary. Add a private field to a sample database row and verify it stays out of public JSON. | How could a database migration accidentally expose data? |
| IIQ-008 | A volume keeps data beyond a container's lifetime. Test a restart and explain how migrations differ from seed data. | How would you prove a database is ready for queries? |
| IIQ-009 | A provider interface lets the caller use different implementations. Trace missing, mock and invalid settings. | How would you prove mock mode makes no paid requests? |
| IIQ-010, IIQ-011 | Break a local assertion, follow its exit status through the task runner and identify the CI step that must fail. | How can a green pipeline hide missing coverage? |
| IIQ-012 | Rehearse the setup instructions without relying on an already running process. List filesystem state and runtime state separately. | Which local assumptions tend to break a clean build? |

## First design review

Read the [payment scenario](PRODUCT_REQUIREMENTS.md) and [architecture](ARCHITECTURE.md). Two engineers click Acknowledge at the same time. Draw both requests before reading the proposed request flow.

A strong explanation identifies the authorized actor, the conditional update, the transaction that records the event, the losing request's response and how both screens converge. Explain what happens if the connection drops immediately after commit.

## Beyond the foundation

1. **Backend and SQL** — Build a validated endpoint and inspect a query plan. Explain indexes, transactions and request lifetimes.
2. **Identity and UI** — Trace a session across the API and clients. Test unauthorized access, stale cached data and keyboard navigation.
3. **Simulation and real-time systems** — Replay duplicate samples and reconnect after missed events. Explain idempotency, meaning repeated delivery has the same effect as one delivery.
4. **Applied AI** — Evaluate structured outputs against fixtures. Compare a plausible explanation with one supported by evidence. Measure retrieval quality on seeded incidents before considering agent tools.
5. **Cloud and system design** — Diagram deployment, secrets, observability and rollback. Use measured load to justify caching, queues or service extraction.
