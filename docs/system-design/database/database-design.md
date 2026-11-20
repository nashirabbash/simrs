# Database Design

Status: technical design based on an author-approved interview; not institutionally validated.

## 1. Purpose and scope

PostgreSQL 18 is the transactional data source for one hospital installation. Complete, authoritative DDL is in [`schema.sql`](schema.sql); this document explains the model, integrity rules, and operational boundaries without duplicating column definitions.

Data covers employee and account identities, authority, inventory, technical work, reports, loans, documents, notifications, and audit. No patient fields exist. Employee data comes from a controlled dummy dataset; direct HR integration and vendor accounts are out of scope.

Classification includes internal and confidential data: credentials, contacts, decisions, technical history, and document metadata require restricted access. Actual hospital data volume and growth rate have not been measured. The demo test profile is 1,000 assets, 10,000 operational records, 1,000 accounts, and 100 active users; these figures are not an estimate of or evidence for hospital capacity. Production retention awaits institutional policy.

## 2. Conceptual model

Mermaid blocks retain the textual relationship view. The editable draw.io model has four pages and is the sole graphical source for PNG exports. Cardinalities show optionality and multiplicity; the DDL defines physical constraints and delete behavior.

### 2.1 Identity, organization, and assets

[Editable draw.io page: identity, organization, and assets](../diagrams/database-model.drawio#identity-inventory) · [PNG preview](../diagrams/database-model-1.png) (page: **Identity and inventory**).

```mermaid
erDiagram
  accTitle: Identity organization and asset relationships
  accDescr: Employee accounts and key versions connect to stase and the physical location hierarchy; assets may initially lack a room or organizational assignment.
  STASES o|--o{ EMPLOYEES : has
  EMPLOYEES ||--o| ACCOUNTS : owns
  ACCOUNTS ||--o{ SESSIONS : opens
  ACCOUNTS ||--o{ OFFLINE_QUEUE_KEYS : unlocks
  EMPLOYEES ||--o{ LOAN_MANDATES : receives
  STASES ||--o{ LOAN_MANDATES : scopes
  STASES ||--o{ ROOMS : assigns
  BUILDINGS ||--o{ FLOORS : contains
  FLOORS ||--o{ ROOMS : contains
  ROOMS o|--o{ ASSETS : locates
  STASES o|--o{ ASSETS : responsible_for
  STASES o|--o{ ASSETS : uses
  VENDORS o|--o{ ASSETS : supplies
```

### 2.2 Reports and work

[Editable draw.io page: reports and work](../diagrams/database-model.drawio#reports-work) · [PNG preview](../diagrams/database-model-2.png) (page: **Reports and work**).

```mermaid
erDiagram
  accTitle: Issue report and technical work relationships
  accDescr: Reports preserve reporter and evidence; submission staging is separate, and task findings and assignment history remain attributable.
  ASSETS ||--o{ REPORTS : relates
  EMPLOYEES ||--o{ REPORTS : reports
  REPORTS o|--o{ REPORTS : duplicates
  REPORT_SUBMISSION_INTENTS ||--o{ REPORT_SUBMISSION_MANIFEST : stages
  STORED_FILES ||--o{ REPORT_SUBMISSION_MANIFEST : manifests
  REPORTS ||--o{ REPORT_FILES : evidence
  STORED_FILES ||--o| REPORT_FILES : file
  REPORTS o|--o{ TECHNICIAN_TASKS : handled_by
  TECHNICIAN_TASKS ||--o{ TASK_ASSIGNMENT_HISTORY : assignment
  TECHNICIAN_TASKS ||--o{ TECHNICAL_FINDINGS : findings
  TECHNICIAN_TASKS ||--o{ TASK_SUPPORTERS : supporters
  REPORTS ||--o{ REPORT_STATUS_HISTORY : status
  REPORTS ||--o{ REPORT_WITHDRAWALS : withdrawals
  REPORTS ||--o{ ADMIN_FOLLOWUPS : followups
```

### 2.3 Schedules, vendor services, and documents

[Editable draw.io page: schedules, vendor services, and documents](../diagrams/database-model.drawio#schedules-vendor-documents) · [PNG preview](../diagrams/database-model-3.png) (page: **Schedules, vendor, documents**).

```mermaid
erDiagram
  accTitle: Scheduling vendor and document relationships
  accDescr: Due cycles retain multiple attempts with one qualifying success, while vendor service and document versions reference their source records.
  ASSETS ||--o{ MAINTENANCE_SCHEDULES : scheduled
  MAINTENANCE_SCHEDULES ||--o{ SCHEDULE_CHANGE_PROPOSALS : proposed_changes
  MAINTENANCE_SCHEDULES ||--o{ SCHEDULE_CYCLES : cycles
  SCHEDULE_CYCLES ||--o{ SCHEDULE_RESULTS : attempts
  TECHNICIAN_TASKS o|--o{ VENDOR_SERVICES : work
  SCHEDULE_RESULTS o|--o{ VENDOR_SERVICES : activity
  VENDORS ||--o{ VENDOR_SERVICES : provider
  ASSETS ||--o{ DOCUMENT_SERIES : owns
  DOCUMENT_SERIES ||--o{ DOCUMENT_VERSIONS : versions
  STORED_FILES ||--o{ DOCUMENT_VERSIONS : file
```

### 2.4 Loans, notifications, and audit

[Editable draw.io page: loans, notifications, and audit](../diagrams/database-model.drawio#loans-notifications-audit) · [PNG preview](../diagrams/database-model-4.png) (page: **Loans, notifications, audit**).

```mermaid
erDiagram
  accTitle: Loan notification and audit relationships
  accDescr: Loans retain custody and loss history; notification delivery jobs and attempts remain separate from business actions and immutable audit.
  ASSETS ||--o{ LOANS : requested
  EMPLOYEES ||--o{ LOANS : requester
  LOANS ||--o{ LOAN_APPROVALS : decisions
  LOANS ||--o| LOAN_HANDOVERS : handover
  LOANS ||--o| LOAN_RETURNS : return
  LOANS ||--o| LOAN_LOSS_RECORDS : loss
  LOANS ||--o{ LOAN_LOSS_EVENTS : loss_history
  LOANS ||--o{ LOAN_EXTENSIONS : extensions
  LOANS ||--o{ LOAN_CUSTODIAN_HISTORY : custodians
  ACCOUNTS ||--o{ NOTIFICATIONS : receives
  NOTIFICATIONS ||--o| JOBS : delivered_by
  JOBS ||--o{ JOB_ATTEMPTS : attempts
  ACCOUNTS o|--o{ AUDIT_EVENTS : actor
```

The diagrams are relationship overviews; [`schema.sql`](schema.sql) remains the source for the complete physical schema.

### 2.5 Entity summary

| Group | Main tables | Purpose |
|---|---|---|
| Identity | `employees`, `accounts`, `sessions`, `activation_codes`, `captcha_challenges`, `rate_limit_keys`, `offline_queue_keys` | Employees, access, sessions, activation, abuse controls, and wrapped account queue keys. |
| Authority | `loan_mandates`, `stase_appointments` | Time-bounded loan mandates and leadership appointments with decision evidence. |
| Organization/inventory | `stases`, `buildings`, `floors`, `rooms`, `vendors`, `assets` | Location hierarchy, units, providers, and assets, including actual off-site location. |
| Files | `stored_files` | Private file metadata, scan state, size, and hash. |
| Reports | `report_submission_intents`, `report_submission_manifest`, `reports`, `report_files`, `report_status_history`, `report_withdrawals`, `admin_followups` | Idempotency, staged file manifest, reports/evidence, status changes, withdrawal decisions, and admin follow-up. |
| Work | `technician_tasks`, `task_assignment_history`, `task_supporters`, `technical_findings` | Accountable issue, maintenance, calibration, and post-return tasks with assignment history and findings. |
| Schedules | `maintenance_schedules`, `schedule_change_proposals`, `schedule_cycles`, `schedule_results` | Per-asset intervals, change proposals, due cycles, and repeatable results. |
| Loans | `loans`, `loan_approvals`, `loan_extensions`, `loan_custodian_history`, `loan_handovers`, `loan_returns`, `loan_loss_events`, `loan_loss_records` | Requests, approvals, current due date, custody, handover, inspection, loss events, and settlement. |
| Services/documents | `vendor_services`, `document_series`, `document_versions`, `report_photo_grants` | Vendor work without accounts, manual/SOP versions, and restricted photo access. |
| Operations | `notifications`, `jobs`, `job_attempts`, `audit_events` | Persistent notifications, observable delivery attempts, and change history. |

## 3. Physical schema source

`schema.sql` is the sole source for table and column names, types, nullability, defaults, checks, FKs, indexes, and uniqueness rules. Do not duplicate the column dictionary here; physical changes must update the DDL and related contracts together. The application generates UUIDs. Timestamps use `timestamptz`; schedule obligations use `date`; file limit is 100,000,000 bytes.

### 3.1 Important types and indexes

- The permanent asset ID is a UUID; `inventory_code` and serial number are unique when present. Assets may initially lack a unit or known location. Actual location distinguishes a room, an off-site vendor service, and unknown location.
- Status and category domains use text `CHECK` constraints, avoiding enum types that complicate migrations.
- Reports attribute post-return damage through `origin` and `return_loan_id`; one return can create at most one damage report.
- `report_submission_intents` makes `client_submission_id` unique per account forever, including after report acceptance. Its manifest lists staged files; final payload hash is set on acceptance and identifies identical retries. Database `receiving` maps to API `staged`.
- One loan slot per asset is enforced by a partial unique index for `reserved`, `active`, and `loss_pending` only. Requests do not reserve assets. `current_due_at` tracks the approved due date after handover and extension; request and handover dates remain historical.
- One live issue task per report, one successful schedule result per cycle (failed/incomplete attempts remain repeatable), one pending schedule proposal per schedule, one pending extension per loan, and one registered delivery per notification are enforced by unique or partial unique indexes.
- Head appointments are unique per unrevoked type/unit scope; loan mandates are unique per unrevoked employee/unit scope. Expired/replaced records remain historical and are explicitly revoked.
- History uses `ON DELETE RESTRICT` FKs. Historical accounts, employees, assets, reports, and files are disabled or marked, not deleted.
- `schedule_change_proposals.proposed_changes`, audit snapshots, and `route_snapshot` are JSON limited to proposals/snapshots. Identity and operational rules remain relational columns/FKs.

## 4. Integrity: SQL and transactions

### 4.1 Enforced by PostgreSQL

PKs/FKs, uniqueness, not-null, value domains, simple ranges, file size and hash shape, one account per employee, per-account submission idempotency, one loan slot, and operational unique indexes are defined in the DDL. `ON DELETE RESTRICT` preserves history. Business data has no bulk-delete or cascade policy.

### 4.2 Enforced by application transactions

Do not use PostgreSQL `CHECK` constraints to imply cross-table rules, actor identity, or time-dependent rules. Mutations must authorize against current state, then lock rows in this order: authorization rows, location/unit rows in sorted order, asset rows in sorted order, and finally feature rows. Deactivation and placement changes follow the same order to prevent reference/asset deadlocks and deactivation races. Validate every precondition, update with `WHERE version = expectedVersion`, write audit, and commit source changes with required notification jobs. A stale version returns a conflict without overwrite.

- Check employee eligibility, account/stase status, mandate, appointment, validity period, and self-approval restrictions. Self-recorded mandates require evidence. Employee/role/stase/status changes atomically invalidate sessions.
- Deactivate location hierarchy only after active children/assets are handled; a room may remain an asset's physical location when its stase is inactive.
- Keep location, responsibility, usage, and fitness separate; only a technician assigned to related work may assess fitness.
- Route loan approvals using the current using unit, preserve decisions, and restart routing if that unit changes. Final approval/handover rechecks lifecycle, slot, room, fitness, units, report holds, blocking schedules, vendor service, and post-return inspection.
- Lock the same asset for every loan-eligibility change—including location, fitness, lifecycle, report holds, schedules, vendor services, loss, and inspection—so concurrent transactions cannot pass stale checks.
- Enforce report/duplicate transitions: duplicates point to a same-asset primary without cycles; detaching requires a reason; unresolved reports continue to hold; rejection clears only that report's hold; unrepairable work requires admin follow-up. Status and assignment history are append-only.
- Require every attached file to be clean and validated before report finalization; a staged intent is not an operational report. Rejected-photo replacement/removal must not alter an accepted submission.
- Calculate cycle dates from actual completion and verified intervals, cap certificate validity, keep the prior schedule binding until proposal approval, and cancel stale reminders when a cycle changes. Failed results do not renew calibration validity or clear a hold.
- On return, close the loan immediately, record condition/location, create the required inspection task, and create a system-origin report attributed to the recording admin if damaged. Link the damage report and inspection to the same task. The next loan remains blocked until technician inspection establishes fitness.
- Record missing and rediscovered events separately from final loss settlement. Rediscovery records actual room and inspection task; loss settlement requires a hospital decision and evidence. `loss_settled` is not a return and does not make the asset available.
- Check active/acting Head of IPSRS, named external approval evidence, vendor-service mode and movement, and technician fitness before off-site vendor-serviced assets can be loaned again.
- Enforce photo-grant periods, queue ownership, file scanning, audit attribution, and activation/CAPTCHA/rate-limit attempt bounds. Technical history does not grant photo access.
- Permit asset disposal only with reason and evidence and no reservation, active/loss-pending loan, or vendor-service hold; disposal is final.
- Allow offline-intent edits/deletion only while staged and before first attempt. After an attempt, reconcile server status before edits; freeze manifest and final payload hash on acceptance.
- Permit SOP withdrawal only after a clean effective replacement exists; preserve every prior version and withdrawal decision.

The DDL deliberately does not claim these cross-table guarantees as SQL constraints. A failed transaction must not leave audit/outbox records without the corresponding source change, or vice versa.

## 5. Access, performance, and operations

The API is the only database client; database credentials are never given to the browser. Use parameterized SQL and least privilege. Sessions store secret/CSRF digests, not raw tokens. Files use private storage keys and never accept client paths; downloads go through the API after authorization. Database hashes/metadata do not replace file storage or malware scanning.

Indexes support asset lookup by location/unit/status; reports by asset/reporter/status; tasks by owner/status; schedules by due date; loans by custodian/unit/status; unread notifications; ready-job claims; and audit by entity/actor. Pagination uses stable `created_at,id` ordering as defined by the API contract. No database partitioning, replicas, or cache are planned for MVP; add them only if measured query load and actual retention justify them.

Notification jobs are written in the same transaction as the triggering source change. The Elysia worker claims jobs using `FOR UPDATE SKIP LOCKED`, a 2-minute lease, 30-second heartbeat, at most 5 attempts, backoff of 1m/5m/15m/1h, a 20-second send timeout, and admin retry after exhaustion. External delivery can be ambiguous or duplicated; exactly-once delivery is not claimed. In-app tasks remain authoritative.

## 6. Migration, security, and recovery

This DDL is an initial baseline for an empty database, not migration history. Implementation will store reviewed, numbered `.sql` migrations and apply them in order; production changes require an approved backup and recovery procedure. No target compatibility is claimed until PostgreSQL 18 is tested on the selected image/host.

TLS, database firewall/networking, storage/backup encryption, retention, audit access, file scanning, secret management, and backup-key custody require confirmation and deployment verification. Daily database and file backups must be consistent and encrypted; a separate target is not yet confirmed. The SRS sets test objectives of RPO 24 hours and RTO 8 hours; these are not measured results.

## 7. Prerequisites and validation limits

Institution name, actual inventory/location data, hospital transaction volume and growth, retention policy, schedule-rule basis, WhatsApp credentials/template, scanner, backup target, key custody, and production topology remain unvalidated. This document records author design decisions, not hospital approval. The DDL executed in embedded PostgreSQL 18.6 (PGlite 0.5.16), creating 47 tables and passing representative constraint checks. Native draw.io pages were rendered through the draw.io viewer. These checks do not establish target Fedora/Podman deployment or application behavior.

## 8. Revision history

| Version | Date | Change |
|---|---|---|
| 1.0-draft | 2026-11-18 | Replaced the blank template with a domain design and PostgreSQL 18 DDL based on the interview and ADR-0003. |
