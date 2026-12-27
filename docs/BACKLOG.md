# IIQ-EPIC-01 · Engineering foundation

Deliver a reproducible workspace, three minimal application shells and local validation. All tickets are P0 for this milestone. IIQ-001 is complete. IIQ-002 is in review. IIQ-003 through IIQ-012 are proposed and each needs approval. Points estimate relative complexity, with 33 points in total.

## Dependency order and acceptance criteria

Read the prerequisites as direct dependencies. Follow the [workflow](DEVELOPMENT_WORKFLOW.md) to expand each row into a file-level proposal and test plan before implementation. The [learning guide](LEARNING_GUIDE.md) pairs each group with an exercise.

| Ticket | Deliverable | Requires | Points | Acceptance evidence |
| --- | --- | --- | ---: | --- |
| IIQ-001 | Project documentation | None | 2 | Seven linked documents define scope, mock mode, architecture, conventions, learning and backlog. Only Markdown changes. |
| IIQ-002 | Workspace and task runner | IIQ-001 | 3 | Pin compatible Node and pnpm versions, commit lockfile and local Turbo dependency. Frozen install succeeds twice. Verify workspace globs and root task discovery with a temporary sample package. |
| IIQ-003 | Shared tooling | IIQ-002 | 3 | Strict TypeScript presets, ESLint and Prettier work from root. A valid sample passes and deliberate type, lint and formatting mistakes fail their respective checks. |
| IIQ-004 | Express shell | IIQ-003 | 3 | Separate app and listener. Validate port configuration. A Supertest check asserts HTTP 200 and the expected health body from GET /health. Invalid port fails clearly. |
| IIQ-005 | Next.js shell | IIQ-003 | 3 | Start the web server, confirm the IncidentIQ heading renders, type-check and build for production. Keep the page minimal. |
| IIQ-006 | Expo shell | IIQ-003 | 3 | Start Metro on a configurable port, type-check and export a supported bundle containing the initial screen. Record any device testing separately. |
| IIQ-007 | Shared contracts | IIQ-004, IIQ-005, IIQ-006 | 3 | Extract the health shape to a public Zod schema. Infer its type, verify API and client imports, accept the expected response and reject malformed input. |
| IIQ-008 | Local storage | IIQ-003 | 3 | Start PostgreSQL through Compose. Apply migrations to a clean database, verify the vector extension and a sample query, rerun migrations safely and check data persists after restart. |
| IIQ-009 | Environment defaults | IIQ-004, IIQ-008 | 2 | Document settings in .env.example and ignore local secrets. Start without an AI key, assert mock selection and reject invalid or unavailable providers. No live calls or analysis implementation. |
| IIQ-010 | Root test suite | IIQ-007, IIQ-009 | 3 | Aggregate existing tests and add representative integration coverage. Verify actual test counts, offline AI behavior and nonzero exit on a deliberate local failure. Restore the passing case. |
| IIQ-011 | GitHub Actions | IIQ-010 | 3 | On an authorized pull request verify frozen install, formatting, lint, types, tests and applicable builds. Confirm a failing check is visible. Require no paid AI secrets. |
| IIQ-012 | Onboarding rehearsal | IIQ-011 | 2 | Repeat documented setup from a clean install. Check each app, database, contracts and quality commands. Record platform limitations and update README and reusable cloud instructions as needed. |

The API ticket owns its first endpoint test. IIQ-010 coordinates tests across packages. IIQ-008 enables vector storage only. Semantic retrieval and analysis remain outside this milestone.

## IIQ-002 verification

On macOS arm64, Node 24.24.0 and pnpm 11.29.1 ran local Turbo 2.11.17. Both workspace globs discovered [temporary packages](LEARNING_GUIDE.md#workspace-exercise-iiq-002). The root build ran the shared task before its consumer. A cache hit restored a missing output and a shared input change invalidated both builds. After removing the samples, two frozen installs preserved the root lockfile. The repository currently has zero child build tasks.

## Next proposal · IIQ-003

Propose strict TypeScript presets, ESLint and Prettier with passing and failing samples before adding shared tooling.

## Future delivery sequence

After the foundation review, split the [product requirements](PRODUCT_REQUIREMENTS.md) into separately estimated tickets.

1. Add service persistence, API validation and authorization (FR-001 and FR-002).
2. Build the synthetic metrics replay, dashboard and detection rules (FR-003 through FR-005).
3. Implement transitions, timeline persistence and live updates (FR-006, FR-007 and FR-012).
4. Implement mock analysis and failure cases before optional live integration (FR-008 and FR-009).
5. Add mobile acknowledgement, notifications and similarity search (FR-010, FR-011 and FR-013).
