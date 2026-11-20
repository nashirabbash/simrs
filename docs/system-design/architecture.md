# Architecture of the Hospital Medical Equipment Management System

_Design baseline v0.3 · 18 November 2026 · arc42 9.1 · primary reader: AI coding agent._

Status: Project author-approved design decisions from an interview; institutional validation, implementation, and acceptance evidence are not yet available. The project aims to demonstrate the full MVP, with a path to future hospital use. All operational prerequisites in §11 are also gates for demo completion.

**Reading order for agents**

1. Read the [SRS](../requirements/SRS.md) for behavior and acceptance, then §2–4 for constraints and strategy. Each work item should map to an SRS ID and an owner boundary.
2. Select a feature in §5. Follow relevant scenarios in §6 and concepts in §8; read the §9 ADR if changing a decision. Map actors, authorization, data ownership, transactions, and failure paths.
3. Before implementing contracts, use the §5.3 pointers. Domain, database, and API contracts have an author-approved baseline; implementation must follow their respective sources and does not imply institutional validation.
4. Before claiming acceptance, gather §10 evidence and close all §11 gates. A configuration or screen is not evidence that behavior works.

| Source | Authority |
|---|---|
| [PRD](../requirements/PRD.md) | Product goals, MVP scope, user needs |
| [SRS v0.3](../requirements/SRS.md) | Observable behavior, acceptance thresholds, requirement IDs |
| This document | Architecture realization, responsibility boundaries, scenarios, risks |
| [CONTEXT.md](../../CONTEXT.md) | Canonical domain terminology |
| [ADRs](#9-architecture-decisions) | Rationale and consequences of selected architecture decisions |
| [arc42 template](../../arc42-template-EN-withhelp-markdown/arc42-template-EN.md) | Documentation structure; generic examples are not system requirements |

Mermaid blocks provide the textual diagram view. Native editable draw.io files provide the graphical source for PNG previews; previews are linked only after export from current draw.io sources.

## 1. Introduction and Goals

### 1.1 Requirements Overview

The primary goal is a unified, traceable inventory of all medical and supporting equipment at one hospital. The full MVP remains in scope: accounts, inventory/QR, offline report queue, technical work, maintenance/calibration, loans, manuals/SOPs, history/audit, dashboard, and admin CSV exports.

Behavioral details are in SRS `REQ-FUNC-001–021`. Official employee-database integration, vendor accounts, multi-tenancy, patient records, AI prediction, spreadsheet import, and overlapping calendar-based equipment reservations are out of scope.

### 1.2 Quality Goals

| Priority | Goal | Architectural impact |
|---|---|---|
| 1 | Data integrity and reliability | Transactions, exclusive reservations, idempotency, local acknowledgement |
| 2 | Security and authority | API authorization, role separation, encrypted queue, upload quarantine |
| 3 | Clear, familiar UI | Role-specific mobile/desktop flows; validate through research and task testing |
| 4 | Availability and recovery | Persistent jobs, separate backup, measured restore |
| 5 | Performance | Queries measured against the SRS data and load profile |

This order guides trade-offs; lower-priority goals remain obligations. Architecture goals are distinct from project demo or launch schedules.

### 1.3 Stakeholders

| Role | Documentation needs | Current standing |
|---|---|---|
| Project author/student | Decide design and follow up prerequisites | Project decision-maker |
| AI coding agent | Feature boundaries, connected contracts, invariants, completion evidence | Primary reader and implementer |
| IPSRS/asset management | Assess asset, work, interval, and approval workflows | Institutional validator not confirmed |
| Clinicians/heads of stase | Assess information access, reporting, loans, and UI usability | User research not conducted |
| Internal technicians | Assess assignment, vendor work, schedules, and outcomes | Operational validation not confirmed |
| Hospital IT/security | Assess network, HTTPS, operations, keys, backup, and recovery | Institutional validator/operator not confirmed |

Author approval sets the project baseline, not hospital approval. Substitute reviewers may provide preliminary feedback; it does not replace the required RS user validation for demo completion.

## 2. Architecture Constraints

| Constraint | Design consequence |
|---|---|
| One installation per hospital, internal access only | One HTTPS origin; no public ingress or tenant partitioning |
| TanStack Start + TypeScript | Separate UI container; data and business authorization through Elysia |
| Elysia + TypeScript as the sole backend | One modular application by feature; UI does not access PostgreSQL directly |
| One PostgreSQL instance | Business data, sessions, audit, and persistent jobs in one database |
| Fedora Server, rootless Podman, systemd/Quadlet | Replaces the earlier Docker decision; three application containers |
| Host had 40 GB free at interview | Measure actual capacity; allocate for images, database, files, logs, and backup staging |
| PWA on Chrome/Safari per SRS | Test camera, cache, storage, and re-login on real devices |
| No mandatory paid subscription for application core | Host/self-hosted services; record integration and infrastructure costs |
| Vendors have no accounts | Internal technician records work based on vendor evidence |
| Patient data is outside the domain | Forms, photos, documents, cache, logs, and test data remain free of patient data |

Design baseline (not a tested compatibility claim): Bun 1.x for Elysia, Node.js 24 LTS for TanStack Start, TypeScript 5.x, TanStack Start 1.x, Elysia 1.x, PostgreSQL 18. Pin exact patches in lockfiles/images and prove them on the target; no installed-version claim is made.


## 3. Context and Scope

### 3.1 Business Context

```mermaid
flowchart LR
    accTitle: Equipment management business context
    accDescr: Three user groups interact with the internal system; an operator supplies dummy employee data and vendor evidence, while WhatsApp is an external notification channel.
    clinician["Clinicians and heads of stase"]
    technician["Internal technicians"]
    admin["Admin, including IPSRS function"]
    system["Equipment management system"]
    employee_data["Dummy employee dataset"]
    vendor["Vendor without account"]
    whatsapp["WhatsApp API"]
    clinician -->|Search, report, borrow| system
    technician -->|Work and schedules| system
    admin -->|Manage and approve| system
    employee_data -->|Operator seed| system
    vendor -->|Manual evidence| technician
    system -->|Task summary| whatsapp
    whatsapp -->|Assignment message| technician
```

[Editable business-context diagram](diagrams/business-context.drawio) · [PNG preview](diagrams/business-context.png).

| Partner | Input to system | Output from system |
|---|---|---|
| Clinician | Login identity, QR ID, reports, loan requests | Basic cross-stase information, SOPs, own report and loan status |
| Head of stase | Decisions on equipment currently used by their stase | Requests requiring their approval |
| Technician | Task progress/results, schedules/technical results, vendor evidence | Cross-stase technical history, tasks, reminders |
| Admin | Accounts, assets, units/locations, decisions, handover/return | Dashboard, authorized audit, CSV, notification failures |
| Operator/dummy dataset | Active employees, roles, stase, asset seed | Seed validation/import results; not direct HR synchronization |
| Vendor | Evidence entered by technician | No portal or API |
| WhatsApp API | Delivery outcome as supported by provider | Task summary and internal link; no patient data |

### 3.2 Technical Context

| Channel | Data/business mapping | Trust and failure boundary |
|---|---|---|
| Browser → reverse proxy → UI/API, one HTTPS origin | All user interactions | Device trusts certificate; API validates session, permission, and input |
| Browser camera/manual ID input | QR carries inventory ID only | QR is not a credential or proof of permission |
| Operator local seed | Initial employee/asset dataset | Validate references and uniqueness; no direct HR connection |
| API → WhatsApp provider | Assignment summary | Server-side credentials; task remains valid if channel fails |
| API → local host scanner | Quarantined files | Unscanned files cannot be read or cached |
| Host backup scheduler → separate NAS/media | Consistent encrypted database/file copy | Target, capacity, keys, and access procedure unconfirmed |

Internal HTTPS still needs a valid secure context for browser features; a developer-machine loopback exception does not prove camera/PWA operation on LAN phones.[^1]

## 4. Solution Strategy

| Driver | Strategy | Details |
|---|---|---|
| Consistent agent implementation | Feature modules, one backend, one database | §5; avoid delegation layers that add no real boundary |
| Competing state and loan changes | PostgreSQL transactions checking current state | §6.3; physical locks/constraints belong in database contract |
| Network interruption | Limited cache and per-account encrypted queue | §6.1 and §8.2 |
| Restart with work pending | Persistent jobs, explicit claiming and recovery | §6.2, §6.4, ADR-0003 |
| Existing host operations | Rootless Podman + Quadlet; host ingress/backup/scanner services | §7, ADR-0001 |
| Local data safety after logout | Unlock key in memory; online login required to unlock again | §8.2, ADR-0002 |
| Future hospital continuation | Separate deployment configuration from operational settings | §7 and §11 gates |

No broker, Redis, microservices, or plugin framework is needed for this scope. Genuinely different needs require design review rather than speculative scaffolding.

## 5. Building Block View

### 5.1 Whitebox Overall System — Level 1

```mermaid
flowchart LR
    accTitle: Internal application building blocks
    accDescr: The browser loads the UI and accesses one API; cache and local queue are separate, and the API is the only path to database and files.
    browser["Browser and PWA"]
    cache[("Equipment and document cache")]
    queue[("Encrypted queue")]
    ui["TanStack Start UI"]
    api["Feature-based Elysia API"]
    database[("PostgreSQL")]
    files[("Controlled file volume")]
    browser -->|Load application| ui
    browser -->|Single-origin HTTPS| api
    browser -->|Limited reads| cache
    browser -->|Save and sync| queue
    api -->|Transactions| database
    api -->|Upload and read| files
```

[Editable building-blocks diagram](diagrams/building-blocks.drawio) · [PNG preview](diagrams/building-blocks.png).

| Black box | Responsibility | Interface/boundary |
|---|---|---|
| Browser/PWA | Role-specific presentation, scanning, PDF reader, cache, queue, and status | API for server data; browser storage is not server authorization authority |
| UI container | Serves TanStack Start application | No business mutation logic or database connection |
| API container | Sessions, authority, validation, business operations, file access, job processing | Single server write boundary; success only after required operations persist |
| PostgreSQL | Relational data, integrity, history, sessions, persistent jobs | Not exposed to user networks |
| File volume | PDFs/photos and versions with linked metadata | Not a public static directory; quarantine is separate from scanned files |

### 5.2 Backend Whitebox — Level 2

Group code by feature; internal structure follows actual feature needs. Final folder names are selected in technical design; do not create one file per layer by default.

| Feature/owner | Owned data/operations | Important relationships |
|---|---|---|
| Accounts and access | Dummy employees, accounts, activation, sessions, roles, head-of-stase authority | Provides authorization context; final loan approval requires designated Head IPSRS when applicable |
| Inventory | Asset identity, procurement, vendors, three unit/location concepts, lifecycle, QR | References for reports, schedules, loans, documents |
| Reports and work | Reports, priority, assignment, progress, outcomes, reopening | Loan hold signal; vendor work remains through internal technician |
| Maintenance/calibration | Schedules, outcomes, technical fitness, obligation changes, approvals | All technicians record results and propose obligation changes; admin verifies changes before effect |
| Loans | Requests, approvals, reservations, handover, return | Atomically checks current asset, use, fitness, and issue state |
| Equipment documents | Manuals/SOPs, versions/effective dates, file metadata | File published only after scan and authorization |
| Notifications | In-app messages, reminders, delivery jobs, outcomes/retries | Consumes jobs from source-feature transactions; does not create duplicate tasks |
| History and audit | Change events and authorized history views | Important audit events commit with source transaction |
| Dashboard | Aggregate/filter queries and metric definitions | Reads feature owners; not a duplicate source of truth |

CSV export belongs to the feature owning each list and follows authorized filters. Seeding is an operator function, not an importer feature. History shows asset context; audit records changes and actors. Access to one does not automatically grant access to the other.

### 5.3 Level 3 and detailed contract pointers

Level 3 focuses on high-risk boundaries: local queue ↔ API, loan transaction ↔ asset condition, and source transaction ↔ notification job. §6 scenarios explain these boundaries. Observable behavior follows the SRS; physical schema, API wire contract, and domain states follow their respective sources below.

| Work concerns | Read/use |
|---|---|
| Code components/structure | [technical-design.md](technical-design.md) |
| Persistence/queries/concurrency/migrations | [database-design.md](database/database-design.md), [schema.sql](database/schema.sql) |
| API request/response | [api-spec-guide.md](api/api-spec-guide.md), [OpenAPI](api/openapi.yaml) |
| Invariants/transitions | [invariants.md](domains/invariants.md), [state machine](domains/loan-state.drawio), [transition table](domains/state-transition-table.md) |
| Changing architecture decision rationale | Relevant ADR in §9 |

These contract documents carry an author-approved baseline, not institutional validation or implementation evidence.

## 6. Runtime View

### 6.1 QR, cache, and offline report synchronization

```mermaid
sequenceDiagram
    accTitle: Safe report queue and retry
    accDescr: Reports are encrypted before being treated as locally saved; retries after timeouts use the same identity and payload is removed only after the acknowledgement is stored locally.
    participant clinician as Clinician
    participant pwa as PWA
    participant local as Local queue
    participant api as Elysia API
    participant db as PostgreSQL
    clinician->>pwa: Scan ID and write report in active session
    pwa->>local: Write ciphertext and submission identity
    local-->>pwa: Local transaction succeeds
    pwa-->>clinician: Saved locally, not yet received by server
    Note over pwa,api: After logout or restart, online login unlocks the queue
    pwa->>api: Submit report with same identity
    api->>db: Authorize, deduplicate, save report and audit
    db-->>api: Commit or return prior submission result
    Note over pwa,api: Lost response does not mean commit failed
    pwa->>api: Retry same identity if no acknowledgement exists
    api->>db: Retrieve saved result
    api-->>pwa: Acknowledgement and server report identity
    pwa->>local: Persist acknowledgement first
    local-->>pwa: Acknowledgement stored
    pwa->>local: Remove acknowledged payload
```

[Editable offline-report diagram](diagrams/offline-report.drawio) · [PNG preview](diagrams/offline-report.png).

QR is matched against the exact ID. Online, retrieve current server data; offline, show only matching cached data and its update time. Equipment/document cache age and eviction follow `REQ-FUNC-008/017`; old cache does not produce an additional age warning contrary to the SRS.

A report is not finalized until every attached photo has uploaded and passed scanning; otherwise no operational report/notification exists and the local queue remains. See the file-upload contract for staged upload and finalization.

A failed local write means the report was not saved. Server rejection or expired session preserves the queue with clear status. If stase/permission/account changes, show a conflict and retain payload; do not silently replace reporter or stase. Loans/approvals are not queued offline.

### 6.2 Review, internal/vendor work, and WhatsApp

```mermaid
sequenceDiagram
    accTitle: Separate task assignment and notification delivery
    accDescr: Task, audit, and notification job are stored together; the worker sends after commit and records the outcome without creating a second task.
    participant admin as Admin
    participant api as Elysia API
    participant db as PostgreSQL
    participant worker as Elysia worker
    participant wa as WhatsApp API
    admin->>api: Review, prioritize, and assign
    api->>db: Transaction for task, audit, and notification job
    db-->>api: Commit
    api-->>admin: Task recorded
    worker->>db: Claim ready job
    db-->>worker: Task summary and destination
    worker->>wa: Send summary and internal link
    wa-->>worker: Provider-supported outcome
    worker->>db: Record outcome or failure
    admin->>api: View outcome or retry failed delivery
    api->>db: Reschedule delivery for the same task
```

[Editable task-notification diagram](diagrams/task-notification.drawio) · [PNG preview](diagrams/task-notification.png).

Only the assigned technician may update report progress. Vendors perform external work; the designated internal technician records evidence and results. `completed` means ordinary work is concluded with a result; it does not itself establish fitness. Unrepairable work remains `awaiting_followup` until the actual administrative follow-up is completed. Reopen only an erroneous/incomplete closure to `reviewed`, preserving assignment history and requiring reassignment before progress resumes. A new incident requires a new report linked to prior history.

### 6.3 Approval, reservation, and handover

```mermaid
sequenceDiagram
    accTitle: Atomic loan approval
    accDescr: All active employees may request online loans for their own active stase or an explicit management mandate. Current using-unit approval applies when required. A head-of-stase requester skips only that own approval stage and requires designated Head IPSRS final approval; no eligible head means the request waits without bypass.
    participant employee as Requesting employee
    participant head as Current using-unit head
    participant admin as Authorized admin
    participant ipsrs as Designated Head IPSRS
    participant api as Elysia API
    participant db as PostgreSQL
    employee->>api: Submit online request
    api->>db: Record request and usage context
    Note over employee,db: Request does not reserve equipment
    opt Current using unit requires approval
        alt Eligible distinct head is appointed
            head->>api: Approve within own unit scope
            api->>db: Save approval and context version
        else No eligible approver is available
            api->>db: Keep request waiting without bypassing approval
        end
    end
    alt Requester is a head of stase
        ipsrs->>api: Give required final approval
    else Other eligible requester
        admin->>api: Give final approval
    end
    Note over employee,ipsrs: If no active designated/acting Head IPSRS exists, request waits. Ordinary admin cannot substitute
    api->>db: Recheck current state and create exclusive reservation
    alt Conflict or approval no longer valid
        db-->>api: Reject without new reservation
        api-->>employee: Explain conflict or rerouting
    else All guards pass
        db-->>api: Commit reservation and audit
        api-->>employee: Approved, not yet handed over
        admin->>api: Record handover and condition
        api->>db: Revalidate and activate loan
    end
```

[Editable loan-approval diagram](diagrams/loan-approval.drawio) · [PNG preview](diagrams/loan-approval.png).

Active reservations/loans, ineligible lifecycle, unfit or unassessed fitness, and unresolved issue holds block approval/handover. Merely reviewing a report does not release its hold; a technical disposition is required. Request dates do not reserve future calendar slots. Common borrowing access is not role inheritance.

Changing the using unit invalidates prior approvals and recalculates the route. Material request changes require cancellation and a new request. The requester may cancel before handover; admin cancellation requires a reason. Cancellation releases the reservation and is audited. After handover, use the return workflow; rejected/cancelled requests cannot be revived.

A new issue report creates a hold on new loans, not an automatic diagnosis or return. Closing one report does not clear other holds. Every return closes the loan immediately and creates a mandatory pending-assignment inspection; technician assignment may be absent. No overdue count accrues while awaiting assignment, but no new loan is allowed until the assigned technician inspects and marks fit. The system records status; it cannot guarantee prevention of physical use.

### 6.4 Schedules, intervals, and reminders

```mermaid
sequenceDiagram
    accTitle: Persistent schedules and reminders
    accDescr: Technicians record results and propose obligation changes; an admin verifies every change before it takes effect. Workers dispatch unique in-app reminders and WhatsApp jobs, recording delivery outcomes and resuming after restart.
    participant tech as Technician
    participant admin as Admin
    participant api as Elysia API
    participant db as PostgreSQL
    participant worker as Elysia worker
    participant wa as WhatsApp API
    tech->>api: Record result or propose obligation change
    api->>db: Record result or save proposal and audit, keeping current obligation active
    opt Obligation change proposal
        admin->>api: Verify evidence and approve or reject
        api->>db: Record decision and effective schedule
    end
    Note over tech,admin: Verified obligations include interval, due date, source/basis, deactivation, and blocking policy
    worker->>db: Claim due reminders that remain valid
    db-->>worker: Schedule, recipients, reminder identity
    worker->>db: Save unique in-app reminder and WhatsApp delivery job
    worker->>wa: Send reminder
    wa-->>worker: Provider-supported outcome
    worker->>db: Record delivery outcome
    Note over worker,db: Recipients are responsible technician and admin. H-30, -15, -7, -5, -3, -1, 0, then every 7 days overdue
    Note over worker,wa: Outage catch-up sends only latest relevant reminder
```

[Editable schedule-reminder diagram](diagrams/schedule-reminder.drawio) · [PNG preview](diagrams/schedule-reminder.png).

All technicians may record results. Changes to interval, due date, source/basis, deactivation, or blocking policy are proposals; admin verifies evidence before any obligation change takes effect. The current schedule remains binding while a proposal is pending. Intervals follow verified per-asset source/policy; the next interval is calculated from actual performance date and capped at verified certificate/regulatory end. In-app and WhatsApp reminders are due H-30,-15,-7,-5,-3,-1,0, then every seven days overdue; outage catch-up sends only the latest relevant reminder. WhatsApp provider remains an operational prerequisite.


### 6.5 Uploads and failure handling

Files enter quarantine, are checked for actual size/type, scanned locally, and then published through version metadata and authorized access. Scanner failure or a pending result keeps the file unpublished. Upload failure or full storage does not create a false complete document/photo; the prior valid version remains accessible.

When API/database is unavailable, UI distinguishes network failure from business rejection; only agreed offline flows remain usable. After restart, workers resume valid persistent jobs. Interrupted-upload handling and recovery of uncommitted file/metadata must follow the file and database contracts.

## 7. Deployment View

### 7.1 Infrastructure Level 1

```mermaid
flowchart TB
    accTitle: Internal deployment on Fedora Server
    accDescr: One host runs three rootless containers and host services for HTTPS, scanning, and backup; backup media is outside the application host.
    device["Device on internal network"]
    subgraph host["Fedora physical server"]
        proxy["Host HTTPS reverse proxy"]
        ui["TanStack Start container"]
        api["Elysia and worker container"]
        db[("PostgreSQL container")]
        files[("File and quarantine volume")]
        scanner["Local malware scanner"]
        backup["Host backup scheduler"]
    end
    target[("Separate NAS or media")]
    device -->|One origin| proxy
    proxy -->|UI| ui
    proxy -->|API| api
    api -->|Private network| db
    api -->|Controlled access| files
    api -->|Scan quarantine| scanner
    db -->|Recovery point| backup
    files -->|Recovery point| backup
    backup -->|Encrypted backup| target
```

[Editable deployment diagram](diagrams/deployment.drawio) · [PNG preview](diagrams/deployment.png). Backup arrows show data sources, not a guarantee of a consistent recovery point.

| Environment | Mapping | Required evidence |
|---|---|---|
| Development/testing | Dummy data, local services, separate configuration | Feature tests; localhost does not prove hospital network/device behavior |
| Demonstration | Author's physical server, internal HTTPS origin, rootless Podman | Reboot, volume persistence, device TLS trust, scanner, WhatsApp, load, restore, relevant validation |
| Hospital operations | Separate hospital installation/configuration | Hospital approval, actual capacity, institutional data/policies, all §11 gates |

### 7.2 Infrastructure Level 2 and operations

Quadlet integrates containers with the systemd lifecycle.[^2] Deployment must demonstrate rootless startup after reboot without an interactive operator login; actual configuration defines dependency/readiness units and restart policy.

- The reverse proxy is the sole ingress; publish UI/API only through that origin and restrict the database to authorized networks.
- Map PostgreSQL, published files, quarantine, and backup staging volumes explicitly with tested UID/GID ownership and SELinux labels; do not disable host controls to hide permission errors.
- Give the scanner only the required access to quarantine. Client filenames/paths never become host paths.
- The host backup process captures matching database/file recovery points. Verify consistency, encryption, key distribution, capacity, and restore together, including recovery keys for the offline queue.
- Restore in a clean environment with known image/migration versions; restore database and files, verify integrity, then reopen service.
- Releases identify UI/API versions, migrations, backup prerequisites, and rollback or forward recovery. Installation, account, incident, and backup/restore runbooks are implementation deliverables and are not claimed to exist.

The host is one failure domain; three containers do not provide high availability. CPU/RAM, resource limits, software versions, domain/CA, NAS/media, scanner, and spare capacity remain to be determined.

## 8. Cross-cutting Concepts

### 8.1 Identity, sessions, and authorization

For every read/mutation, the API checks role, account status, stase, and operation scope. Cross-stase read access does not grant write or bulk-export access. Admin does not inherit clinician/technician functions; head-of-stase authority is a limited clinician privilege; loan requests are available to all active employees for their own active stase or an explicit management mandate. A head-of-stase's own request requires the designated Head IPSRS for final approval; ordinary admins cannot substitute. If no active designated/acting Head IPSRS exists, the request waits.

Server-side sessions use random IDs in `HttpOnly`, `Secure`, `SameSite=Lax` cookies, with CSRF protection for mutations. Approved timeout/reset values are in `REQ-FUNC-002` and `REQ-SEC-002`; password policy, hash parameters, and rate-limit/CAPTCHA thresholds still need detailed security design. Deactivation/reset invalidates sessions; expiry locks local access without deleting the queue.

### 8.2 Cache, keys, and local queue

Use transactional browser storage for ciphertext and queue metadata. Keep queue lifecycle separate from equipment/document cache. Logout clears non-queue cache and in-memory keys; pending ciphertext remains available to its originating account after authorized online login.

Per-account data keys are protected by a server key; reopening requires online authentication. Password changes must not make pending data unrecoverable. Specify and review key wrapping/rotation, nonces, inactive-account recovery, and key backup before queue implementation. See ADR-0002 for the decision and threat boundaries.

Request persistent storage and handle denial/quota failures. Guarantees cover application-initiated deletion; user-cleared site data, platform eviction without persistence, private browsing, device loss, and endpoint compromise remain residual risks.[^3] Encryption at rest does not protect against malicious scripts running while the session/key is unlocked.

### 8.3 Transactions, conflicts, and persistent jobs

Persist each business-state change and audit event atomically. Store task notification jobs in the same transaction. Never report a write conflict as success; return actionable state. Preserve idempotency identity and actor identity across retries.

Workers use safe claiming, persistent status, and recovery for jobs abandoned by a dead process. Lease, retry limit, backoff, deduplication retention, and provider delivery outcomes are defined by the detailed contracts. Guaranteeing one internal task/report does not guarantee WhatsApp is never delivered twice.

### 8.4 Files, CSV, and privacy

`REQ-PERF-002` and `REQ-SEC-003` govern size limits and upload controls. Metadata, versions, and access follow the owning feature; quarantined files are not available to readers/cache. Scan locally rather than sending institutional data to a public service.

CSV is admin-only, follows source-feature permissions/filters, and neutralizes spreadsheet-formula cells. Exports omit passwords, activation codes, secrets, and unnecessary employee fields. Patient data is prohibited, including inadvertent content in photos/notes.

### 8.5 Audit, observability, and retention

Separate business-change audit from diagnostic logs. Business events retain actor, time, object, change, and decision reason/scope; account deactivation preserves attribution. Logs record outcomes/correlation for sync, background work, reminders, scanner, and backups without sensitive payloads.

Approved demo retention is in the SRS: no automatic deletion of business/audit records, operator-controlled dataset reset, and separate demo log/backup policy. Production policy, legal hold, deletion authority, key custody, alert recipients, and confidential activation-code/temporary-password delivery require authorized operational decisions.

### 8.6 UI consistency and metric definitions

UI distinguishes locally saved, pending, failed, locked, and server-accepted states; do not conflate them in success indicators. Use role-specific navigation, consistent labels, accessible keyboard/labels, and status information that does not rely on color alone.

Research will determine visual references, UI language, minimum devices, and usability criteria. Detailed design defines dashboard sources, reference dates, filters, and metric meaning; aggregate values must reconcile to source lists.

## 9. Architecture Decisions

These ADRs record rationale, alternatives, and consequences. Read only the ADR triggered by a change.

| ADR | Decision | Read when changing |
|---|---|---|
| [0001 — Rootless Podman and Quadlet](decisions/0001-podman-rootless-quadlet.md) | Use available host runtime and systemd lifecycle | Runtime, startup, host network, or container mapping |
| [0002 — Online login to unlock offline queue](decisions/0002-online-unlock-offline-queue.md) | Ciphertext persists; unlock key is available after online authentication | Offline/restart/logout, key recovery, or device threat model |
| [0003 — Persistent jobs in PostgreSQL](decisions/0003-postgresql-persistent-jobs.md) | Source transaction and job are atomic; worker runs in Elysia | Notifications/reminders, retry, crash recovery, or worker topology |

## 10. Quality Requirements

### 10.1 Quality Requirements Overview

Normative values belong to the SRS, not to diagrams. The initial synthetic profile uses 1,000 assets, 10,000 operational records, and 1,000 accounts; this is an approved test assumption, not an RS survey result. Record workload, data distribution, host resources, versions, duration, and payload for reproducibility.

| Category | Normative source | Evidence |
|---|---|---|
| Capacity, p95, large files | `REQ-PERF-001–002` | k6, data/host profile, file-size and resource boundaries |
| Authorization, privacy, files, sessions | `REQ-SEC-001–005` | Negative cross-role/stase/account tests, CSRF, scanner, secret exposure |
| Offline and idempotency | `REQ-REL-001–002` | Browser/API fault injection, not only mocked success |
| Backup and availability | `REQ-REL-003`, `REQ-AVAIL-001` | Clean-environment restore, DB/file/key integrity, calendar monitoring |
| Audit and operations | `REQ-FUNC-020`, `REQ-OBS-001`, `REQ-COMP-002` | Change trail, audit tampering denial, log redaction/retention |
| Browser and usability | `REQ-PORT-001`, SRS UI constraints | Real devices, research, task tests, documented feedback |

### 10.2 Quality Scenarios

| ID | Context and stimulus | Response/acceptance criterion |
|---|---|---|
| QS-01 | Network drops after report server commit | Same-identity retry yields one report; local payload clears only after persisted acknowledgement |
| QS-02 | Logout/restart with pending report | Ciphertext persists; another account cannot open it; authorized online login by owner unlocks it |
| QS-03 | Two admins approve same equipment request concurrently | At most one compatible reservation/active loan; other receives conflict; audit remains consistent |
| QS-04 | Using unit changes after head approval | Old approval cannot pass final approval or handover |
| QS-05 | Process dies or WhatsApp fails after task commit | Task remains available; job recovers, outcome is visible, retry does not duplicate task |
| QS-06 | Schedule changes/completes before old reminder is due | Obsolete reminder is canceled; each valid reminder is unique by defined identity |
| QS-07 | API/CSV/file request uses unauthorized role or ID | Denied without disclosure/change; includes unassigned technician and cross-account clinician cases |
| QS-08 | Disallowed/oversized file, scanner outage, or full disk | No completed published file; clear error; prior version and pending report remain |
| QS-09 | k6 runs representative profile on target configuration | Capacity/p95 meets `REQ-PERF-001`; incorrect business responses do not count as success |
| QS-10 | Host is lost; operator restores into clean environment | Data/files/keys usable; integrity and RPO/RTO verified per `REQ-REL-003` |
| QS-11 | Process stops, host reboots, or dependency is not ready | Startup/recovery is observable; readiness is not reported before core operations are ready |
| QS-12 | User scans/reports, performs technical work, or approves | Task success, time, errors, and assistance recorded; thresholds set after research baseline |

Monthly availability requires a sufficient calendar monitoring period; a smoke test cannot prove the monthly target. No application test results are claimed here.

## 11. Risks and Technical Debts

### 11.1 Demo and hospital acceptance gates

The author selected all listed prerequisites as mandatory before declaring the demo complete. Initial status is unconfirmed/unproven, not work that may be silently skipped.

| Gate | Follow-up/validation owner | Closing evidence |
|---|---|---|
| CPU/RAM profile, versions, capacity and separation of 40 GB free space | Author; IT for RS profile | Host inventory and load/upload/storage/reboot results |
| Domain/CA, phone trust, internal DNS, renewal | Author/IT | Chrome/Android and Safari/Apple devices trust HTTPS and support camera/PWA |
| Separate NAS/media, retention, capacity, key custody | Author/IT | Consistent backup, monitored failures, measured DB/file/key restore |
| WhatsApp provider, access, credentials, template, egress | Author/IT/IPSRS | Real message to authorized test number; outcome/retry tested |
| Local scanner, resources, quarantine, upload recovery | Author/security/IT | Unscanned/failed-scan file cannot be read or cached |
| Account policy, employee refresh, activation/reset, offline conflicts, retention | Author proposes; authorized parties validate | Detailed security/operations contract, review, negative/recovery tests |
| Regulations/intervals, asset catalog, authority, operational workflow | IPSRS/compliance; author follows up | Source/workflow validation, not automatic certification claim |
| UI and actual users | Author and user representatives | Research, language/devices, usability thresholds, task tests |
| Performance, security, availability, restore, operator runbook | Author/QA/IT | §10 evidence and demo by an operator other than builder |

Institutional validators are not confirmed. If they cannot participate, gates remain open per the author's decision. UI research and detailed contracts remain outstanding; completing this arc42 document does not close those gates.

### 11.2 Priority risks

| Risk | Impact | Control/residual boundary |
|---|---|---|
| Single host fails | Entire service unavailable | Separate tested backup; containers are not HA |
| Availability target versus recovery time | One long outage may exceed monthly downtime budget | RTO does not guarantee availability; measure both and escalate if host profile is insufficient |
| Browser deletes data or device is lost | Pending reports lost outside application control | Request persistence, honest save status, sync when available, explain platform limits |
| XSS/compromised device while key unlocked | Queue content may be exposed | Validation/encoding, script controls, hardening, threat review; at-rest encryption is not runtime isolation |
| Server key lost or backup lacks recovery key | Ciphertext cannot be recovered | Separate key custody/backup and recovery test before implementation |
| Large files/versions exhaust disk | Upload/DB/backup failure | Resource limits, capacity/alerts, authorized retention; do not erase history to hide exhaustion |
| False reports hold loans | Equipment unavailable for new loans before review | Admin review and audit; do not treat every report as diagnosis |
| WhatsApp retry after ambiguous outcome | External message may duplicate | Record uncertainty, use provider idempotency if available; internal task remains singular |
| Unit/regulatory rules not authorized | Approval/interval may not match hospital practice | Separate author decision from institutional validation; retain basis/history |
| Agent treats template as final decision | Implementation diverges | §5.3 pointers, explicit contract status, contract approval before implementation |

No implementation debt is claimed because code has not been implemented. Open design decisions remain gates, not hidden implementation TODOs.

## 12. Glossary

[CONTEXT.md](../../CONTEXT.md) is the canonical glossary. When changing domain terminology, update the glossary first, then review requirements, contracts, and diagrams that use it.

| Term used here | Canonical entry |
|---|---|
| Asset/equipment | Asset |
| Stase/organizational unit | Stase |
| Responsible unit | Responsible unit |
| Current using unit | Current using unit |
| Physical location/room | Physical location |
| Asset lifecycle | Asset lifecycle |
| Technical fitness | Technical fitness |
| Equipment issue report | Issue report |
| Technician task | Technician task |
| Vendor work | Vendor work |
| Reservation | Reservation |
| Loan/active loan | Loan / Active loan |
| Work completed | Completed work |

Document history: v0.1, 18 November 2026 — author-interview arc42 baseline. v0.2, 18 November 2026 — synchronized detailed interview decisions and actual contract references; institutional validation remains open. v0.3, 18 November 2026 — retained Mermaid textual views; added editable native draw.io sources and 2× PNG previews with reference-matched grayscale styling, English labels, and improved connector clearance.

[^1]: MDN. “Secure contexts.” https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts
[^2]: Podman. “podman-systemd.unit — systemd units using Podman Quadlet.” https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html
[^3]: MDN. “Storage quotas and eviction criteria.” https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria