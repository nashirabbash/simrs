# ADR-0003 — Persist jobs in PostgreSQL and process them in Elysia

Status: accepted by the project author, 18 November 2026. Schema and retry/lease policies are now defined in the [database contract](../database/database-design.md) and [worker protocol](../technical-design.md#schedules-and-persistent-jobs); implementation evidence remains pending.

Assignments and reminders must survive restarts without duplicating business tasks. Write notification jobs to PostgreSQL in the same transaction as their source change, then dispatch ready jobs from the Elysia application. This preserves the selected single database and three-container topology.

Memory-only timers lose work when a process dies. Redis/a broker and a separately deployed worker would add operational components without measured need. Transactional job recording serves concrete notification requirements; it is not a requirement to publish every domain change to a generic event bus.

## Consequences

- Claims, leases, attempts, retry schedules and abandoned-claim recovery are persistent; outcomes require the current lease owner token.
- Schedule changes/completion cancel obsolete reminders; stable reminder identities prevent duplicate in-app entries.
- Dispatch follows commit. Application tasks remain authoritative when WhatsApp fails, and retry reuses the same source task.
- One internal task does not guarantee one external message. Provider acceptance followed by timeout can produce ambiguous delivery or duplicates; use provider idempotency where supported, without claiming exactly-once.
- Worker processing shares API resources and must be included in load tests. Splitting it into another deployment requires an explicit topology change.
- The host scheduler performs backup independently of the application worker.

Read the linked worker protocol and [source transactions](../technical-design.md#data-models-and-transactions) when changing dispatch, claims, recovery, or worker topology. Prove crash recovery and transaction boundaries, not only successful dispatch.
