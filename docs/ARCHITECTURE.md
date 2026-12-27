# Architecture

This is the target design. The [foundation tickets](BACKLOG.md) introduce only tooling, minimal application shells, a health contract, local storage and configuration. Product behavior follows in separate tickets.

## System boundaries

```mermaid
flowchart LR
    Web[Next.js] --> Client[Typed API client]
    Mobile[Expo] --> Client
    Client -->|REST| API[Express API]
    Simulator[Seeded simulator] --> Metrics[Metrics module]
    Metrics --> Incidents[Incident module]
    API --> Metrics
    API --> Incidents
    Incidents --> DB[(PostgreSQL + pgvector)]
    Metrics --> DB
    Incidents --> Events[Socket.IO]
    Metrics --> Events
    Events --> Web
    Events --> Mobile
    API --> Analysis[Analysis module]
    Analysis --> Mock[Local fixtures]
    Analysis --> Live[Optional OpenAI API]
```

Express hosts the modules and event gateway in one process. The simulator supplies samples to the API. The API owns authorization, business rules, database writes and provider selection. Clients retrieve the current state over HTTP on initial load and reconnect. Events update connected views after changes commit.

## Planned repository map

```text
apps/
  web/src/                 app/, features/, components/, hooks/, lib/
  mobile/                  app/ routes and src/ features, components and hooks
  api/src/                 app.ts, server.ts, config/, middleware/, modules/
packages/
  contracts/               Zod schemas and inferred public TypeScript types
  api-client/              HTTP transport and response validation
  database/                Drizzle schema, migrations and queries
  simulator/               seeded service metrics and logs
  eslint-config/           shared lint rules
  typescript-config/       strict base and runtime-specific presets
infrastructure/docker/     compose.yaml
.github/workflows/         ci.yml
docs/                      decisions, requirements and delivery plan
```

Use the directory name under the `@incidentiq/` scope. Root configuration will include `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `turbo.json`, `.nvmrc`, `.editorconfig`, `.gitignore` and `.env.example`. Introduce files with their owning tickets.

| Consumer | Allowed internal runtime dependencies |
| --- | --- |
| web, mobile | api-client, contracts |
| api-client, simulator | contracts |
| api | contracts, database, simulator |
| contracts, database | No application imports |

Keep contracts independent of React, Express and storage. Map database rows to explicit public fields before serialization. A new private column must never silently expand an API response. Keep package dependencies acyclic.

## Request and event flow

For an acknowledgement, the route checks authentication and input, the controller extracts the incident ID and actor, and the service checks authorization and the allowed transition. A repository performs a conditional update and appends a timeline event in one transaction. If two engineers acknowledge simultaneously, only one update succeeds. Return a conflict to the second caller and refresh its view.

Publish the new state after commit. A disconnect can lose a notification, so clients must be able to recover from the persisted snapshot. Introduce durable delivery if later requirements demand guaranteed alerts.

Organize `modules/` by auth, services, metrics, incidents, notifications and AI. Add routes, controllers, services, repositories and mappers as each responsibility arises. Keep Express app construction separate from opening the listening socket so tests can exercise requests directly.

## Decision record

| Decision | Benefit | Cost or reason to revisit |
| --- | --- | --- |
| ADR-001 · pnpm workspace and Turborepo | Share contracts and coordinate builds in one change | Requires explicit dependency and cache boundaries |
| ADR-002 · Modular monolith | One deployment and simple database transactions | Revisit if ingestion needs independent scaling |
| ADR-003 · Dedicated Express API | Web and mobile use the same authorization and business rules | Adds a server and network boundary |
| ADR-004 · PostgreSQL, Drizzle and pgvector | Learn SQL directly and keep relational and vector queries together | Requires migration discipline and query plan analysis |
| ADR-005 · Provider interface | Test analysis offline and isolate vendor behavior | Both providers must pass the same contract tests |

Next.js App Router and Expo own presentation. Evaluate Tailwind CSS for web styling and TanStack Query for API caching with their feature tickets. Proposed ports are web 3000, API 4000, Metro 8090 and local PostgreSQL 5432. Keep them configurable.

## AI provider contract

A provider is an interchangeable implementation of one operation. The analysis service passes a sanitized incident snapshot, bounded metrics and synthetic log excerpts to the selected provider. Validate results at runtime before display.

| Server setting | Expected behavior |
| --- | --- |
| AI_PROVIDER omitted or mock | Use local fixtures only. Never initialize a live client or require a key. |
| AI_PROVIDER=openai | Once implemented, require server-only OPENAI_API_KEY. Fail configuration clearly if missing. |
| Unknown or unavailable provider | Reject configuration without exposing secrets or switching providers silently. |

For the [payment scenario](PRODUCT_REQUIREMENTS.md), a successful fixture could return this shape.

```json
{
  "provider": "mock",
  "summary": "Payment latency increased during CPU saturation.",
  "possibleCauses": ["Traffic spike", "CPU-intensive background work"],
  "recommendedActions": ["Compare request volume", "Inspect recent deployments"],
  "severity": "SEV-2"
}
```

The server assigns provenance. Suggested severity never changes stored severity automatically. Add fixtures for timeout, invalid output and unavailable providers. Assert zero external calls in mock tests. Treat logs as untrusted data and keep recommendations advisory. Retrieval with pgvector and agent tools require later design review.
