# SIMRS equipment management technical design

_Baseline 1.0 · 18 November 2026 · author-confirmed detailed interview; institutional validation and implementation evidence remain pending._

## Overview

This document connects requirements to implementation modules, transactions, browser storage, files, and background work. Users are administrators, technicians, clinicians, and employees holding scoped authority. One installation serves one hospital; patient records and patient-identifying content are outside scope.

### Goals and non-goals

- Deliver every MVP requirement in the [SRS](../requirements/SRS.md), including failure, authorization, and recovery paths. A visible screen alone does not establish completion.
- Keep one TanStack Start UI, one Elysia backend, and one PostgreSQL database in three rootless Podman containers managed through Quadlet.
- Limit offline functionality to previously cached information and queued reports. Loans and approvals require a current server connection.
- Exclude HR integration, vendor accounts, overlapping future calendar reservations, multi-tenancy, a message broker, Redis, and a speculative plugin framework.

## Boundary Commitments

| Source | Authority | Read when |
|---|---|---|
| [SRS](../requirements/SRS.md) | Observable behavior and acceptance thresholds | Defining scope or assessing results |
| [arc42](architecture.md) | Context, strategy, deployment, institutional gates | Changing topology or system responsibilities |
| This document | Module integration, transactions, local protocols, technical operations | Implementing cross-contract behavior |
| [Database design](database/database-design.md), [schema.sql](database/schema.sql) | Relations, columns, physical constraints and indexes | Changing persistence, queries, or migrations |
| [API guide](api/api-spec-guide.md), [OpenAPI](api/openapi.yaml) | Payloads, endpoints, wire authorization and errors | Implementing callers or handlers |
| [Invariants](domains/invariants.md), [transitions](domains/state-transition-table.md), [loan diagram](domains/loan-state.drawio) | Guards, actors, states and business effects | Changing workflows or technical outcomes |
| [Glossary](../../CONTEXT.md) | Domain terminology | Introducing or changing a term |

This design does not establish software compatibility, hospital policy approval, or successful acceptance testing. Vendor procedures, employee data, regulatory applicability, confidential delivery channels, and operational infrastructure require evidence from their responsible owners.

Changing payloads, ownership, states, safety guards, or startup prerequisites requires checking the affected contracts above. SQL and OpenAPI are the single sources for physical and wire data shapes; this document does not repeat their full declarations.

## Architecture

### Technology stack

These are engineering design targets, not an inventory of installed software.

| Layer | Target | Responsibility |
|---|---|---|
| UI | TanStack Start 1.x, TypeScript 5.x, Node.js 24 LTS | Serve the UI; use Elysia for all business data and mutations |
| Backend | Elysia 1.x, TypeScript 5.x, Bun 1.x | One modular application; requests and job processing share its process |
| Persistence | PostgreSQL 18, parameterized SQL through a PostgreSQL driver | Relations, sessions, audit and persistent jobs; no mandatory ORM |
| Browser | Service worker, Cache Storage, IndexedDB, Web Crypto | Chrome/Safari coverage from SRS; never the server authorization authority |
| Host | Fedora Server, rootless Podman, systemd/Quadlet | HTTPS reverse proxy, local scanner and backup scheduler |
| External channel | Hospital-approved WhatsApp API | Provider, template and credentials remain unconfirmed; never deliver account credentials |

Pin exact patches, dependency lockfiles, and image digests during implementation after compatibility smoke tests. Reject deployment of an untested combination; these version families do not authorize deploying floating `latest` tags.

### File Structure Plan

The workspace uses `web/` and `be/`. The layout below shows module ownership as features are added; do not create empty layers.
Both packages use the shared lint policy in `be/tooling/eslint/` and keep their own ESLint presets.

```text
web/
  src/
    routes/                  Feature navigation; no database connections
    features/                Feature UI; each feature puts data hooks in hooks/
    offline/                 Queue, key lifecycle, cache and reconciliation
    api/                     Elysia caller following OpenAPI
be/
  src/
    index.ts                 Elysia composition, startup, readiness, shutdown
    features/
      accounts/              Employees, login, sessions, mandates, appointments
      inventory/             Assets, stase, locations, vendors, lifecycle, QR
      reports/               Intake, review, duplicates, withdrawal, technical tasks
      schedules/             Cycles, results, change proposals and reminders
      loans/                 Routing, reservation, custody, return and loss
      documents/             Document versions, photo grants and controlled reads
      notifications/         In-app delivery, claims, dispatch and reconciliation
      oversight/             Dashboard, history, audit and CSV queries
    db/                      Drivers, connections, and transaction primitives
    files/                   Streaming, quarantine, scanning and publication
    security/                Sessions, CSRF, CAPTCHA, hashing and key wrapping
ops/
  quadlet/                   Three containers, dependencies and volumes
  host/                      Ingress, scanner, backup/restore and monitoring
```

Each feature uses concrete routes and transaction functions. Split files when responsibilities genuinely differ; do not generate an interface/repository/factory for every table. OpenAPI connects UI and backend; database models containing private fields are not response DTOs.

Backend HTTP handlers belong in `be/src/features/<feature>/routes.ts`. They validate transport inputs and call feature operations; feature operations may query through the DB transaction interface. Database drivers belong in `src/db/`; feature logic does not depend on handlers. The entry point can define constant or health responses inline if they need no business logic or external I/O.

Frontend routes compose feature UI. UI calls hooks in `web/src/features/<feature>/hooks/`; feature hooks are the route to `src/api/` for raw HTTP and `src/offline/` for raw browser persistence. Data loading does not belong in a route loader. Keep cross-feature imports aligned with module ownership; review indirect dependencies and whether the imported behavior belongs in its designated layer.

## Components and Interfaces

### Module responsibilities

| Module | Owns | Interface and dependencies |
|---|---|---|
| Accounts | Employee projection, accounts, sessions, activation, mandates and appointments | Supplies current identity and scoped authority; operator-controlled dataset updates |
| Inventory | Asset identity, locations, organizational units, vendors and lifecycle | Supplies asset locking and basic data; does not decide technical fitness |
| Reports | Intake, duplicates, tasks, assignments, findings and follow-up | Owns progress/outcomes; changes fitness only through assigned technical work |
| Schedules | Cycles, results, proposals, interval basis and reminders | Uses vendor/certificate evidence; admin verifies obligation changes |
| Loans | Requests, routing, exclusive allocation, handover, return and loss | Uses `G-LOAN`; creates return inspections through Reports in the same transaction |
| Documents/files | File metadata, document series/versions, photo grants and quarantine | Never exposes storage paths; authorizes every online read |
| Notifications | In-app entries, jobs, attempts, leases and delivery outcomes | Receives source changes using the source transaction connection |
| Oversight | History, dashboard and export queries | Uses authorized projections of source data, not another business-state store |

Every mutation follows input validation → current identity/scope → transaction → locks/version check → guards → state/audit/jobs → commit → response. Server time controls decisions. Device event time remains a claim stored separately from server receipt time.

### Accounts and access controls

1. The operator applies approved employee updates transactionally, identifying their batch/source and changes. Partial updates never interpret missing rows as departed employees.
2. Role, stase, or status changes revoke sessions. Authorization checks current records rather than trusting roles copied into cookies.
3. Admin verifies identity before delivering an activation code or temporary password through a confidential internal channel. No email/WhatsApp credential delivery exists. The operator provisions the bootstrap admin outside public registration.
4. Appointments and mandates record holder, period, stase where relevant, management decision authority/date/reference, and recorder. An admin may record their own management-authorized mandate; audit exposes that dual role. Requiring attached evidence for self-recording is a conservative engineering control subject to RS validation, not a claimed interview decision.
5. Reassigning a loan custodian preserves its original requester and borrowing unit. Changing an official alone preserves valid historical approvals; changing the asset's current using unit recomputes the route.

| Security control | Design baseline |
|---|---|
| Session | Random 32-byte secret, digest only in DB; `__Host-simrs_session` with Secure/HttpOnly/SameSite=Lax/Path=/ and no Domain |
| Expiry | 30-minute idle, 12-hour absolute lifetime; server enforcement and last known local deadline |
| CSRF | Per-session synchronizer token on mutations and Origin checking; login/registration also check Origin |
| Password hashing | Argon2id, initially 64 MiB / 3 iterations / parallelism 1; benchmark before pinning |
| Password length | 15–128 Unicode code points; no silent truncation; generic failed-login response |
| Activation | 10 minutes, at most 5 attempts, single-use; store digest rather than plaintext |
| Temporary password | At most 24 hours; mandatory change before other features; reset revokes sessions but preserves queue keys |
| Login abuse | CAPTCHA after 5 failed account+IP attempts/15 minutes; 20 attempts/IP/15 minutes triggers a 15-minute limit; `429` and Retry-After |
| Registration | Self-hosted single-use CAPTCHA; at most 5 attempts/IP/hour; bound challenge issuance too |

Password/hash/rate values beyond SRS fixed limits are reviewable engineering demo defaults, not institutionally approved policy. CAPTCHA uses internal verification without another application container. Challenges must be short-lived, single-use and purpose-bound; validate an accessible path before acceptance. IP limits supplement account limits because hospital users may share NAT.

### Inventory, reporting and fitness

Initial inventory records may be incomplete; loan completeness is derived from the required fields. QR identifies the permanent inventory UUID. A supplied serial remains unique. Availability is derived from guards, not an editable boolean that bypasses safety restrictions.

A report becomes `new` only after finalize, not while uploading photos. Review assigns priority and one accountable technician. A duplicate remains `duplicate` with effective resolution inherited from its primary report. Reject chains/cycles and cross-asset linkage. Detaching restores an independent report hold. Preserve reporter, evidence, findings and assignment history.

The assigned task owner records findings and fitness. Admin cannot overwrite those technical findings. All technicians may record schedule results; this does not grant arbitrary fitness changes without assignment. Unrepairable cases await completed administrative follow-up, not merely approval of a plan.

## System Flows

### Concurrent loan approval

Native editable source: [final-approval.drawio](diagrams/final-approval.drawio) · [PNG preview](diagrams/final-approval.png). The diagram separates committed reservation from a conflicting request; both use the current server-side guards.

```mermaid
sequenceDiagram
    accTitle: Final approval checks current conditions
    accDescr: The API checks current authority and eligibility under shared locks before committing the only asset allocation.
    participant approver as Approver
    participant api as Elysia
    participant db as PostgreSQL
    approver->>api: Final approval and expectedVersion
    api->>db: BEGIN and lock authority, references, asset, loan
    api->>db: Check scope, route, G-LOAN and version
    alt Guards pass and allocation is free
        api->>db: Write reserved, audit and notification job
        api->>db: COMMIT
        api-->>approver: Reservation committed
    else Conflict or changed conditions
        api->>db: ROLLBACK
        api-->>approver: Conflict with authorized explanation
    end
```

Use one lock order throughout: authorization records → referenced organizational/location records in stable ID order → assets in stable ID order → feature rows → assignment/cycle rows. Deactivation and new placement must lock the same reference rows. Never acquire reference locks after asset locks. Asset locking is the common serialization point for intake, fitness, lifecycle/location/unit changes, schedule results, vendor service, and loans; it is not permission to invert preceding locks.

Recheck authorization under compatible locks before commit so employee/grant changes cannot race a decision. Reject stale forms using `expectedVersion`. Deadlock/serialization failures return a retryable conflict without silently repeating non-idempotent operations. The unique allocation index is a backstop, not a replacement for business guards.

Return closes the loan at physical receipt. Its transaction records actual location/condition and creates mandatory inspection, initially unassigned if necessary. A damaged return also creates a system-origin report attributed to the recording admin. Link one inspection task to both report and loan instead of creating duplicate work. Rediscovery after `loss_settled` creates a new event and inspection; it does not reopen a terminal loan.

### Offline queue and complete uploads

Native editable source: [report-submission.drawio](diagrams/report-submission.drawio), pages **Stage every selected photo before acceptance** ([PNG](diagrams/report-submission-1.png)) and **Reconcile uncertain submission and clean up safely** ([PNG](diagrams/report-submission-2.png)). The first page covers upload/finalize; the second covers ambiguous outcomes and acknowledgement-before-cleanup.

```mermaid
sequenceDiagram
    accTitle: Report acceptance waits for every photo
    accDescr: Staging is not report acceptance; the client retains payload until the final acknowledgement is persisted locally.
    participant local as Encrypted IndexedDB
    participant pwa as PWA
    participant api as Elysia
    participant files as Files and scanner
    participant db as PostgreSQL
    pwa->>local: Persist encrypted fields and photos
    pwa->>api: Look up clientSubmissionId
    alt Already accepted
        api-->>pwa: Existing report ID and canonical hash
    else Not accepted
        pwa->>api: Stage manifest with revision
        loop Each selected photo
            pwa->>api: Stream photo to own intent
            api->>files: Quarantine, detect, scan and persist
            api->>db: Record clean or rejected metadata
        end
        pwa->>api: Finalize manifest revision
        api->>db: Lock and verify all photos, then commit report, audit and job
        api-->>pwa: Accepted report ID and canonical hash
    end
    pwa->>local: Persist acknowledgement
    pwa->>local: Remove acknowledged payload
```

- Generate one `clientSubmissionId` UUID per logical report. Reconcile using `absent/staged/accepted`. Stage updates use revision/CAS so finalize cannot accept a superseded manifest.
- The final manifest covers fields and each photo's identity/hash. Server computes the canonical hash from verified content; client hashes alone do not establish uploaded bytes. `(reporter, clientSubmissionId)` remains unique throughout retention. Identical retries return the same report; different content after acceptance conflicts.
- Before any send attempt, drafts may be edited/deleted. After an attempt, look up server status first. Update only an unaccepted staging revision; an already accepted report requires its correction workflow.
- Any failed/rejected photo means no accepted report. Staged text creates no report notification. After confirming non-acceptance, the owner may replace/remove a rejected photo and finalize again.
- Recheck current account/scope and server conditions when sending. Reports about inactive equipment are accepted for admin review with a flag; they do not reactivate equipment or automatically assign work.
- Persist report ID, submission ID and final hash as acknowledgement before removing payload. A crash between these steps permits repeatable cleanup. Logout, quota pressure, rejection and timeout never justify silently deleting pending reports.

### Local key protocol

Generate a versioned AES-256-GCM data key per account on the server. Keep the 256-bit master wrapping key as a host secret outside DB/images. Store wrapped key ciphertext, random 96-bit nonce, key ID/version, and account+version AAD in DB. Never return the master key to the browser. Online unlock requires the active authenticated owner and a `no-store` response; import the data key as a non-extractable browser `CryptoKey` and keep it only in memory.

Each fields/photo encryption uses a fresh random 96-bit nonce, 128-bit tag, and account+submission+item+revision AAD. IndexedDB stores format/key version, nonce and ciphertext, not plaintext or passwords. Editing a draft must not reuse a nonce. Do not derive the data key from a password: password reset must preserve recovery.

Logout, known expiry and restart discard memory keys. An offline browser cannot discover revocation immediately; an unlocked session may write locally until its known deadline, while server transmission always rechecks authority. Admin does not impersonate an inactive owner; recovery requires authorized reactivation and the same owner's login.

Master-key rotation: back up the versioned keyring → rewrap account keys in verified batches → prove unlock and restore → retire old keys only when no wrapper or retained backup needs them. Do not delete old account data-key versions while devices may still hold unsynchronized ciphertext. Production key custody needs hospital approval.

### Cache and photo privacy

Equipment, PDF and photo caches are separate from the queue. Partition by account, clear them at logout, and exclude employee contacts, private audit records and secrets. Equipment lookup uses exact ID; age over 30 days creates a log event, not a user warning.

Authorized PDF/photo reads may be cached for at most 30 days. Encrypt private photo cache using the account data key. For scoped photo access, local expiry is the earlier of 30 days and the grant's `expiresAt`. On reconnect, revalidate permissions/versions and remove revoked content. Client clock manipulation, screenshots, out-of-application copies, and revocation while disconnected remain residual risks expressly accepted for offline viewing. A service worker must not cache all API/file responses as shared public resources.

### Files and document versions

Stream one file per request, up to 100,000,000 bytes. Proxy/API must count actual bytes, not trust Content-Length. Bound concurrency, connection duration, quarantine space and available storage without silently lowering the agreed per-file ceiling. Do not buffer entire 100 MB files in memory.

Generate storage names server-side. Store size, SHA-256, detected type, scan status, uploader and owner relation. Escape original filenames as metadata; reject symlinks/path traversal. Run the local scanner with a timeout and fail closed. Process death or unavailable scanning never makes a file clean.

Publication order: write quarantine → flush file → scan → atomic rename to immutable storage on the same filesystem and fsync directory → commit clean metadata. A pre-commit crash may leave an orphan, never a public file. Reconciliation removes only verified unreferenced or explicitly abandoned staging objects, not historical evidence. Reads pass through authorization handlers, not static directories/public URLs.

Manuals/SOPs use per-asset/type series and immutable dated versions. Replacing the current version is atomic. Withdrawal requires a clean effective replacement. Consequently, harmful old instructions may remain available until replacement; software does not certify document safety.

### Schedules and persistent jobs

Obligation dates use `date`; event timestamps use UTC `timestamptz`. Require `HOSPITAL_TIME_ZONE` as an IANA deployment value rather than assuming the browser or WIB. Calculate the next interval from actual performance; calendar-month addition clamps to the last day when necessary. Apply an earlier verified certificate/regulatory bound. A failed calibration result does not extend validity.

Change proposals retain base version, before/after, reason, vendor source and evidence. Unverified schedules are not operationally active; pending proposals do not alter binding dates. Admin verifies the source rather than inventing arbitrary intervals.

| Job parameter | Initial engineering choice |
|---|---|
| Scheduler | 60-second tick in Elysia; date-based reminders at 08:00 hospital local time |
| Claim | Small batch with `FOR UPDATE SKIP LOCKED` and random lease token |
| Lease / heartbeat | 2 minutes / 30 seconds; outcomes require the current owner token |
| Dispatch | After source commit; 20-second provider request timeout |
| Automatic attempts | At most 5; retry delays 1 minute, 5 minutes, 15 minutes, 1 hour |
| Exhaustion | Visible `failed` outcome; audited admin retry reuses the source job |
| Reminder identity | Schedule/cycle/revision/recipient/channel/offset or overdue week |
| Channels | In-app and WhatsApp at H-30/15/7/5/3/1/0, then every 7 overdue days |
| Outage recovery | Only the latest relevant reminder per cycle/recipient/channel |

Before dispatch, recheck cycle, completion, current recipient/assignment, valid number, and obsolescence. Schedule changes/completion cancel obsolete jobs in the source transaction. Persist provider message ID and the provider's outcome meaning; accepted is not delivered. A timeout after provider acceptance is ambiguous: use provider idempotency where supported, but never promise WhatsApp exactly-once.

In-app entries have unique identities. Workers never recreate source business tasks. UI may poll notifications every 30 seconds while active rather than adding WebSockets without need. Include worker contention in API load testing.

## Data Models and transactions

[DDL](database/schema.sql) owns types, nullability, FKs, checks and indexes. Use opaque UUIDs, snake_case columns, camelCase JSON, monotonically increasing versions, and historical actor/label snapshots on events. Reject unknown write fields and parameterize SQL.

| Transaction | Indivisible changes |
|---|---|
| Employee refresh / disable | Projection/status, session revocation and attributed batch audit |
| Report finalize | Unique submission/manifest, report+attachments, hold, audit and admin notification |
| Assignment/reassignment | Old/new ownership history, task/report state, audit and assignment job |
| Fitness/result | Valid task, findings, applicable fitness/holds and audit |
| Schedule proposal approval | Cycle/revision/binding dates, decision, cancelled old reminders and new jobs |
| Final approval/handover | Current guards, exclusive allocation, decision/custody, location/using unit and audit |
| Return/loss settlement | Custody closure, actual event/location, inspection or formal decision evidence and audit |
| Document publication/replacement | Immutable clean file, effective version pointer and audit; cache revalidation on reconnect |

Indexes follow actual list/filter/worker patterns in the database design. No partitioning/read replica is needed for the synthetic 1,000-asset/10,000-record profile. Measure query plans before adding aggregate caches. Dashboard queries reconcile with source lists using the same filters.

### Dashboard and exports

| Metric | Definition and date basis |
|---|---|
| Asset count | By category/lifecycle; a createdAt filter selects creation cohorts, not historical inventory snapshots |
| Problematic | Distinct assets with unfit fitness or unresolved primary reports, not duplicate report counts |
| Under repair | Distinct assets with in-progress repair tasks, not every assigned task |
| Due/overdue | Active cycles by dueDate; overdue when hospital local date > dueDate without a qualifying completion |
| Active/overdue loan | active/loss_pending; overdue while not received/settled and now > dueAt |
| Pending approvals | pending_unit/pending_final and pending proposals, separated by kind |
| Awaiting inspection | Distinct assets with return/rediscovery inspections not yet passed as fit |

Unit filters explicitly distinguish responsible, using and borrowing units. Dashboard location filters use current recorded location; history uses event snapshots/time. Do not label creation-date filters as “state at a historical date.”

Admin CSV exports use whitelisted columns for assets, reports, loans, and schedule results. Exclude secrets, unnecessary contacts, unauthorized private notes and image contents. Quote CSV correctly and neutralize formula prefixes `=`, `+`, `-`, `@`, including leading whitespace/control characters. Audit export type/filters/actor rather than copying sensitive contents into logs.

## Error Handling

[OpenAPI](api/openapi.yaml) owns error schema/statuses. Errors include a machine code, safe message, authorized field/guard details, and request ID. Never expose SQL, stack traces, credentials, or private report text in general errors.

| Situation | Client behavior |
|---|---|
| 401 / invalid session | Lock queue, retain ciphertext, require online login; do not claim successful submission |
| 403 | Explain access restriction, retain pending content; never switch actors |
| 409 version/state/idempotency | Reload current conditions or reconcile submission; never auto-overwrite |
| 413 / 415 / 422 | Explain limits/fields/types; modify staged content only after confirming non-acceptance |
| 429 | Respect Retry-After; solving CAPTCHA does not bypass rate limits |
| 5xx / timeout / offline | Treat transmission as uncertain; check status before retrying the same identity |
| IndexedDB quota/write failure | Do not claim saved; offer removal of non-queue cache or retry with connectivity |

### Monitoring

API readiness checks DB and core transaction capability; upload readiness separately exposes scanner/storage availability. WhatsApp failure leaves authoritative tasks intact and exposes channel degradation. Liveness must not create restart loops because an external provider is unavailable.

Structured logs record event, UTC time, outcome, request/submission/job ID and duration without report payloads, passwords, activation codes, tokens, data keys or patient data. Track job backlog/age, scan failures, free disk, DB connections, conflicts, p95, backup age and restore duration. An external hospital-network probe measures availability; local health checks alone do not prove user access.

Use `src/logger.ts` in each package. Records are one JSON object per line with an ISO UTC `timestamp`, `level` (`debug`, `info`, `success`, `warn`, `error`), `event`, `outcome`, and applicable correlation IDs or `durationMs`. The logger serializes only these fields; callers must not include sensitive data in their values.

Backend and SSR write to stdout. In production, set `LOG_DEBUG=1` at runtime only when investigating. Browser builds log to DevTools in development only; browser logs are not sent to the server. Log each request outcome and job attempt, meaningful business or sync transition, and integration failure. ESLint flags direct sinks outside the logger; review and runtime tests check event coverage.

## Testing Strategy

These are required implementation evidence scenarios, not tests already executed.

| Interface | Minimum consumer-visible failure checks |
|---|---|
| Accounts/permissions | Role/stase refresh revokes sessions; partial dataset preserves unrelated employees; mandates do not grant approval; ordinary admin cannot approve head-requester exception |
| Inventory | Incomplete asset visible but cannot be loaned; active room under inactive stase valid as location; parent disable with children/assets denied; disposal irreversible |
| Reports/tasks | Duplicate shares work; detach restores hold; non-owner cannot mutate; unrepairable report awaits completed follow-up |
| Schedules | Pending proposal preserves dueDate; failed calibration does not renew; month-end/certificate cap; obsolete/missed/weekly reminders |
| Loan race | Concurrent approvals allocate once; intake/fitness/vendor changes cannot evade G-LOAN; stale form cannot overwrite |
| Return/loss | Normal return still requires inspection; inspection wait is not borrower overdue time; damaged return shares one task; loss settlement is not return; rediscovery does not reopen |
| Offline browser/API | Restart/logout/login/reset recovery; different account; full storage; lost response after commit; failed local acknowledgement; manifest/finalize race |
| Files/privacy | 100 MB boundary, false MIME, scanner failure, publication crash; expired/revoked photo grant, offline residual, logout purge; withdrawal without replacement denied |
| Worker | Crash after claim, expired lease, stale owner token; ambiguous provider result; retry preserves task identity; outage coalescing |
| Reads/exports | Metrics reconcile with filtered lists; non-admin export denied; CSV formula safety; private photos/notes absent from public history |
| Infrastructure | Trusted phone HTTPS, Chrome/Safari, Quadlet reboot, scanner, real WhatsApp, DB/file/key restore, SRS k6 targets and calendar availability monitoring |

Record SRS IDs, synthetic dataset, configuration/versions, steps, expected/actual results, and evidence for each scenario. Use isolated unit checks for standalone logic; use PostgreSQL for lock/constraint/transaction behavior and real browsers for crypto/storage/offline behavior. Source-text assertions or mocked delivery success do not replace end-to-end evidence.

## Migration Strategy and operations

Use numbered SQL migrations with checksums and a migration ledger. An operator uses a migrator role, not the application runtime role. API readiness rejects unsupported schema versions. Apply schema.sql as the initial migration, followed by reviewed incremental changes. Demo seeds are separate and never automatically run against populated databases.

1. Record UI/API/migration release, available capacity and a verified recoverable backup point.
2. Stop new mutations and worker claims; drain transactions/uploads. Reads may remain available for compatible migrations; maintenance still counts toward downtime.
3. Back up a consistent DB/file/key-metadata set, apply transactional migrations where supported, and verify references/constraints/schema version.
4. Smoke-test core paths without destructive production writes, then reopen mutations/workers. On failure, remain in maintenance and choose forward repair or consistent restore.
5. Roll back images only when schema-compatible. Do not run destructive down-migrations that discard audit or files; restore database/files together and account for RPO.

Back up daily at 00:00 hospital time to separately stored encrypted media. The initial consistency strategy freezes API/worker writes, file publication and GC, then takes a consistent `pg_dump` and referenced immutable file copy. Record checksums, schema/release and key IDs; protect key backups through separate custody. Measure freeze duration against 99.5% availability rather than assuming maintenance is free. Expose backup/restore failures to operators.

Demo retention: 30 days for logs/backups; no automatic deletion of business/audit records. Dataset reset requires an explicit operator command outside ordinary UI. Production retention/legal holds/deletion authority, alerts, backup target, TLS trust, hardware sizing and institutional validators remain unconfirmed. Quarterly restore must demonstrate usable database/files/keys within RPO ≤24 hours and RTO ≤8 hours; these are targets, not measured results.

## Requirements Traceability

| SRS | Realization | Detailed contract |
|---|---|---|
| REQ-FUNC-001–005, REQ-SEC-001–005 | Accounts/security and resource checks | OpenAPI auth/grants; INV-01–06, INV-28, INV-33 |
| REQ-FUNC-006–010, REQ-REL-001–002 | Inventory, intake and local storage/key lifecycle | Database; INV-07–09, INV-28–32 |
| REQ-FUNC-011–012 | Reports/tasks/vendor and notifications | Report/vendor transitions; INV-11–17, INV-35 |
| REQ-FUNC-013–014, REQ-COMP-001 | Schedules, proposals and reminder worker | Cycles/results; INV-18–20, INV-36 |
| REQ-FUNC-015–016 | Loans, G-LOAN, inspections and loss | Loan state machine; INV-21–27 |
| REQ-FUNC-017–021 | Documents/files and oversight/audit/CSV | INV-32–34, INV-37; read/export API |
| REQ-PERF-001–002, REQ-AVAIL-001, REQ-OBS-001 | Load profile, streaming, probes and logs | Testing Strategy; arc42 acceptance gates |
| REQ-REL-003, REQ-COMP-002, REQ-INST-001–002, REQ-BUILD-001, REQ-DIST-001, REQ-MAINT-001, REQ-PORT-001, REQ-CM-001 | Deployment/migrations/backups/retention and operator/browser evidence | SRS acceptance; arc42 §7/10/11 |

## Revision history

1.0 — Replaced the generic template after the author-confirmed detailed interview. No application code or acceptance claim is included. Document/schema/diagram validation is separate from runtime behavior; actual check outcomes are reported on delivery.
