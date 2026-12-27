# Development workflow

## From ticket to review

1. Select one unblocked [ticket](BACKLOG.md). Inspect the checkout, branch, local changes, relevant manifests and instructions.
2. Explain the user outcome, acceptance criteria, learning goal and unfamiliar concepts. Compare alternatives against the same constraints. List files, dependencies, risks and proposed tests.
3. Wait for the developer to approve the approach before implementation. Approval applies to that ticket only. Revisit material changes in scope with the developer.
4. Branch from verified main using `<type>/IIQ-<number>-<short-description>`, for example `chore/IIQ-002-monorepo-setup`. Preserve existing work. Keep commits focused and follow Conventional Commits, for example `feat(api): expose health status`.
5. Implement the smallest complete change and test both normal and failure paths. Record commands, expected results, actual outcomes and checks that could not run.
6. Self-review the diff. Prepare a pull request with ticket, rationale, changed behavior, evidence, risks and rollback steps. Include screenshots for visual changes. Publish only when authorized.
7. Reviewers check correctness, security, compatibility, accessibility and test gaps. Resolve blocking findings, rerun affected checks and obtain review before merging to main. Update the backlog and learning notes.

## Engineering conventions

- Enable strict TypeScript. Prefer inferred local types and explicit public return types. Narrow unknown input with schemas. Avoid unchecked assertions and unmotivated any types. Use discriminated unions for mutually exclusive states and type-only imports where appropriate.
- Use PascalCase for types and React components, camelCase for functions, hooks and JSON properties, UPPER_SNAKE_CASE for constants and environment variables, and snake_case for SQL identifiers. Use role suffixes on backend files such as `incident.service.ts`.
- Group UI by feature. Prefer functional components, small client boundaries and Server Components where appropriate. Separate cached server data from local UI state. Cover loading, error, empty and populated views.
- Validate parameters, query strings and bodies. Keep controllers thin. Enforce business rules in services and parameterize queries. Use transactions for related writes, UTC timestamps, consistent errors and structured logs with secrets removed.
- Follow [package boundaries](ARCHITECTURE.md). Use synthetic fixtures and mock AI by default. Explain any new dependency and commit related lockfile changes together.

## Verification by change

| Change | Evidence expected |
| --- | --- |
| Documentation | Review rendered headings and examples, resolve relative links, check ticket IDs and inspect the complete diff |
| Shared types or business logic | Vitest success and rejection cases plus consumer type checks |
| API or storage | Supertest requests, permission failures and isolated database integration checks |
| Web | Component checks and Playwright coverage of critical browser flows |
| Mobile | Jest and React Native Testing Library checks, bundle validation and separately recorded device results |
| Analysis | Contract tests with deterministic fixtures, simulated failures and no paid requests |

For a documentation branch, inspect all seven files. Before staging, inspect untracked files separately because Git excludes them from the ordinary diff. For staged and committed changes, run from the repository root against the verified base.

```bash
git status --short
git diff --check 69c5ab2
git diff --stat 69c5ab2
```

The example base applies to IIQ-001 only. For later tickets use the current branch point. Run applicable root checks from the [README](../README.md) as they become available. Report skipped, failed and unrun checks distinctly. A test run with zero tests provides no evidence.

## Definition of done

- [ ] Acceptance criteria have evidence and the diff stays within scope.
- [ ] Applicable formatting, lint, types, tests and builds pass.
- [ ] Documentation matches available behavior and no secrets appear in the diff.
- [ ] Review findings are addressed and remaining limitations recorded.
- [ ] The developer can explain the trade-offs and has test instructions and interview questions.
