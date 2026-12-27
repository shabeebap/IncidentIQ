# IncidentIQ

IncidentIQ is a planned monitoring and incident management platform for engineers practicing incident response. A synthetic payment service slows down, an alert opens, and an engineer investigates the evidence and records a resolution. The same scenario can run repeatedly without company infrastructure or a paid AI key.

**Phase 1 · Workspace setup (IIQ-002)**

The repository has a pnpm workspace and a local Turborepo runner. Application shells and shared libraries arrive in later tickets. Start with the payment incident walkthrough below.

| Question | Read |
| --- | --- |
| What should the user experience? | [Product requirements and walkthrough](docs/PRODUCT_REQUIREMENTS.md) |
| Where should code live? | [Architecture and mock AI design](docs/ARCHITECTURE.md) |
| How do we propose, test and review changes? | [Development workflow](docs/DEVELOPMENT_WORKFLOW.md) |
| What should an AI pair programmer do? | [Agent instructions](AGENTS.md) |
| What should I learn from each ticket? | [Learning guide](docs/LEARNING_GUIDE.md) |
| What comes next? | [Phase 1 backlog](docs/BACKLOG.md) |

## Developer setup

From the repository root, with [nvm](https://github.com/nvm-sh/nvm) loaded in your shell, run the following commands. The first install reads the exact Node version from `.nvmrc`. Installing pnpm with npm under nvm scopes it to that Node installation. Skip that step if the pinned pnpm is already active.

```sh
nvm install
nvm use
npm install --global pnpm@11.29.1
node --version           # v24.24.0
pnpm --version           # 11.29.1
pnpm install --frozen-lockfile
pnpm exec turbo --version  # 2.11.17
```

In each new shell, run `nvm use` before using pnpm. If the version differs, check `command -v pnpm` for an older installation on your PATH. Use pnpm for all repository dependencies. When changing dependencies, commit the manifest and updated `pnpm-lock.yaml` together.

## Workspace commands

- `pnpm -r list --depth -1` lists projects discovered by pnpm. Add each package manifest one level below `apps/` or `packages/`.
- `pnpm exec turbo run build --dry=json` shows the task graph without running builds.
- `pnpm build` runs package builds in dependency order and caches their `dist/` outputs locally.

At IIQ-002 there are no permanent child packages. Expect zero build tasks. Use the [temporary two-package exercise](docs/LEARNING_GUIDE.md#workspace-exercise-iiq-002) to verify execution and caching.

## Planned commands

The following commands will become available with their owning tickets.

| Stage | Planned commands |
| --- | --- |
| Prepare local storage | `pnpm db:up`, `pnpm db:migrate` |
| Start all apps or one app | `pnpm dev`, `pnpm dev:web`, `pnpm dev:api`, `pnpm dev:mobile` |
| Check changes | `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm test` |
| Stop local storage | `pnpm db:down` |

Keep the default AI provider in mock mode. Live analysis requires a separate ticket and explicit server configuration.
