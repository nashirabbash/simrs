# Coding standards

Run `bun run lint` and `bun run check` from both `be/` and `web/`. Use `bun run format` to apply Prettier without lint fixes.

## ESLint feedback

- **Errors:** more than 300 physical lines per authored JS/TS file, including blank lines; source comments and inline lint directives; empty catches; throwing values that are not errors; direct React `useState`; direct logging sinks outside `src/logger.ts`; detectable layer and feature-file violations.
- **Warnings:** nested ternaries, `else` after `return`, and identifier naming conventions. Matching the naming convention does not make a name descriptive.
- Generated code and build output are excluded. There is no line limit per function.

## Clean code review

- **Simplicity and YAGNI:** choose direct control flow and concrete modules. Add an abstraction only when it owns real behavior or isolates a real dependency. Do not add speculative fallback or backward compatibility. Keep required recovery and error paths.
- **Readability and consistency:** name functions by action, use domain terms, and name policy values with their units, such as `durationMs`. Follow the existing pattern unless it conflicts with the agreed design. Prettier owns formatting. Record rationale that names and structure cannot express in design documentation.
- **Single responsibility:** keep each operation focused. Validation, transaction, and result may stay together when they protect the same invariant. Extract steps for clarity, not to meet a line count.
- **DRY:** centralize a rule that must change in one place. Do not couple independent rules just because their code looks alike.
- **Effects:** use the designated I/O layer. Keep computations, React render, and Redux reducers free of external side effects. Use Redux for application state; mutation of an Immer draft inside its reducer is allowed.
- **Errors and tests:** keep failures observable and map them to accurate outcomes. Prove behavioral changes with runnable evidence. Add regression tests for uncovered bugs and tests for high-risk boundaries.

## Layer and feature files

Follow the [technical design](docs/system-design/technical-design.md#file-structure-plan). Each feature file exports at most one locally implemented function. Framework-required exports, aliases of one function, re-exports and signatures without bodies do not add implementations.

Private helpers, types, and configuration may stay with their owner. Put shared helpers, types, and configuration in `*.helper.ts`, `*.types.ts`, and `*.constants.ts`, respectively. ESLint detects direct function implementations and identifiable exported type/configuration declarations. Review semantic responsibility, helper placement, indirect or computed dependencies, and whether handlers actually delegate business logic.

## Frontend data stack

- Use Axios for HTTP in `web/src/api/`. Do not use `fetch`, XHR, or an alternative HTTP client.
- Run every UI API read and write through TanStack Query in `src/features/<feature>/hooks/`. Use query hooks for reads and `useMutation` for writes. Query provider and client setup may live outside feature hooks. Local persistence is not an API query.
- Use Zod to validate user input before sending it and JSON responses before application code consumes them. Internal objects and binary responses do not require JSON schemas.
- Do not recreate HTTP clients, caching, retries, or validation. Do not embed server origins, tokens, or fake API data in application code. Relative endpoint paths in the API layer and UI copy are allowed.
- ESLint flags direct HTTP and Query hook violations. Review and test that every request follows the required path and rejects invalid input and responses. Review hardcoded values and custom implementations.

## Runtime and process

- **Logging:** use `log()` for request outcomes, job attempts, meaningful business/sync transitions, and integration failures. Verify event coverage in review and runtime tests; ESLint checks direct sinks, not missing events. See [Monitoring](docs/system-design/technical-design.md#monitoring).
- **Latency:** target response time under 1000 ms. Measure it at runtime; formal acceptance uses the workload and limits in `REQ-PERF-001`.
- **Commits:** include a file that records what changed.
- **Migrations:** generate migrations with `bunx prisma`; do not hand-create migration files. Review generated SQL and follow the database release procedure.
