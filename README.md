# IncidentIQ

IncidentIQ is a planned monitoring and incident management platform for engineers practicing incident response. A synthetic payment service slows down, an alert opens, and an engineer investigates the evidence and records a resolution. The same scenario can run repeatedly without company infrastructure or a paid AI key.

**Phase 1 · Documentation review (IIQ-001)**

This checkout contains the design and delivery plan. There is no application to start or dependency to install yet. Start with the payment incident walkthrough below, then review the proposed boundaries before picking a ticket.

| Question | Read |
| --- | --- |
| What should the user experience? | [Product requirements and walkthrough](docs/PRODUCT_REQUIREMENTS.md) |
| Where should code live? | [Architecture and mock AI design](docs/ARCHITECTURE.md) |
| How do we propose, test and review changes? | [Development workflow](docs/DEVELOPMENT_WORKFLOW.md) |
| What should an AI pair programmer do? | [Agent instructions](AGENTS.md) |
| What should I learn from each ticket? | [Learning guide](docs/LEARNING_GUIDE.md) |
| What comes next? | [Phase 1 backlog](docs/BACKLOG.md) |

## Planned developer setup

IIQ-002 will pin Node.js and pnpm after checking compatibility with Next.js, Expo and Express. Node.js 24 LTS is the starting candidate. pnpm will link local packages and Turborepo will schedule their tasks. Docker Compose will provide PostgreSQL with pgvector in IIQ-008.

The intended workflow from the repository root is listed below. Each ticket must verify its commands before marking them available.

| Stage | Planned commands |
| --- | --- |
| Install from the committed lockfile | `pnpm install --frozen-lockfile` |
| Prepare local storage | `pnpm db:up`, `pnpm db:migrate` |
| Start all apps or one app | `pnpm dev`, `pnpm dev:web`, `pnpm dev:api`, `pnpm dev:mobile` |
| Check changes | `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm test`, `pnpm build` |
| Stop local storage | `pnpm db:down` |

Keep the default AI provider in mock mode. Live analysis requires a separate ticket and explicit server configuration.
