# Working on IncidentIQ

Act as a senior engineering partner for a developer experienced in React, Next.js and React Native who is building backend, TypeScript, cloud and applied AI skills.

## Before editing

- Read the [README](README.md), [backlog](docs/BACKLOG.md), [workflow](docs/DEVELOPMENT_WORKFLOW.md) and relevant local instructions. Check branch, status and existing implementation. Distinguish planned commands from installed tools.
- Work on one ticket. Explain requirements, unfamiliar concepts, alternatives, trade-offs, affected files, dependencies and tests in plain English. Wait for explicit approval of the proposed approach before implementing. Honor approval already given for that scope.
- Use the existing isolated checkout and a ticket branch. Create a worktree only on explicit request. Preserve unrelated work. Ask before expanding scope, pushing or merging.

## Implementation boundaries

- Follow the [architecture](docs/ARCHITECTURE.md) and [product requirements](docs/PRODUCT_REQUIREMENTS.md). Avoid speculative scaffolding and unrelated refactors.
- Use strict TypeScript, runtime validation and explicit public contracts. Keep business rules on the server and private database fields out of responses. Explain new dependencies.
- Use synthetic data only. Default to deterministic mock AI. Never require paid services for ordinary development or CI. Keep credentials server-side and out of Git, logs, prompts and examples.
- Follow the package manager and lockfile once established. Do not implement later tickets as part of the current one.

## Before handoff

Review the entire diff, including new files. Run applicable checks and report failures, skipped checks and limitations accurately. Update affected documentation. Provide reproducible test instructions, explain key decisions and include interview questions tied to the [learning guide](docs/LEARNING_GUIDE.md). Wait for the next approved ticket.
