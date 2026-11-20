# Software Requirements Specification
## Hospital Medical Equipment Management System

Version 0.3 — Draft for RS validation  
Prepared by: Project owner/author  
Organization: Hospital (name TBD)  
Last updated: 2026-11-18

## Table of Contents

1. [Introduction](#1-introduction)
   1. [Document Purpose](#11-document-purpose)
   2. [Product Scope](#12-product-scope)
   3. [Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
   4. [References](#14-references)
   5. [Document Overview](#15-document-overview)
2. [Product Overview](#2-product-overview)
   1. [Product Perspective](#21-product-perspective)
   2. [Product Functions](#22-product-functions)
   3. [Product Constraints](#23-product-constraints)
   4. [User Characteristics](#24-user-characteristics)
   5. [Assumptions and Dependencies](#25-assumptions-and-dependencies)
   6. [Apportioning of Requirements](#26-apportioning-of-requirements)
3. [Requirements](#3-requirements)
   1. [External Interfaces](#31-external-interfaces)
   2. [Functional](#32-functional)
   3. [Quality of Service](#33-quality-of-service)
   4. [Compliance](#34-compliance)
   5. [Design and Implementation](#35-design-and-implementation)
   6. [AI/ML](#36-aiml)
4. [Verification](#4-verification)
5. [Appendixes](#5-appendixes)

## Revision History

| Name | Date | Reason For Changes | Version |
|---|---|---|---|
| Project owner/author | 2026-11-17 | Initial SRS from PRD and stakeholder interview | 0.1 |
| Project owner/author | 2026-11-18 | Synchronize detailed author-approved interview decisions and completed design references; institutional validation remains pending | 0.3 |

## 1. Introduction

### 1.1 Document Purpose

This SRS defines the observable functional and quality requirements for the Hospital Medical Equipment Management System. Product, engineering, QA, security, compliance, IPSRS, and hospital IT stakeholders shall use it to design, implement, verify, deploy, and maintain the system. It defines required outcomes, not detailed source-code or database-schema design.

### 1.2 Product Scope

The product provides one hospital-wide system for medical and supporting-equipment inventory, QR lookup, issue reporting, maintenance and calibration scheduling, borrowing approvals, equipment documents, role-specific history, authorized CSV exports, and an administrator dashboard. It supports clinicians using phones and administrators and technicians using responsive web interfaces. Offline use is limited to previously cached equipment information and documents, plus encrypted queued reports; borrowing requires connectivity. Vendor accounts, direct employee-database integration, patient-care records, and multi-hospital tenancy are outside this release.

All features listed as MVP in the associated PRD are in scope. Deployment and operational prerequisites are recorded as confirmed, pending, or unresolved; this document remains a draft pending RS validation.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|---|---|
| Account | A system identity linked to one hospital employee and exactly one primary role. |
| Asset / equipment | A hospital-owned or hospital-managed medical or supporting device tracked by the system. |
| Activation code | A single-use code issued by an administrator, linked to an employee number, and delivered through an internal channel. |
| Admin | Asset-management role. The Head of IPSRS uses an admin account for IPSRS approvals. Admin access does not grant technician or clinician role functions. |
| API | Application Programming Interface. |
| Cache | Previously retrieved equipment or document data kept on a user's personal device for limited offline access. |
| Clinician | Doctor, nurse, or other health worker who views authorized equipment information and submits reports or loan requests. |
| Head of IPSRS | Approver for equipment loans; represented by an admin account. |
| Head of stase | Clinician account with additional approval authority limited to its own stase. This privilege does not grant other role functions. |
| ID | Identifier. |
| IPSRS | Instalasi Pemeliharaan Sarana Rumah Sakit. |
| Offline report queue | Encrypted local storage for reports awaiting server acknowledgement; pending entries remain until acknowledged, subject to browser/device storage limits. |
| p95 | 95th percentile: 95% of measured operations complete at or below the stated response time. |
| PWA | Progressive Web App. |
| QR code | Machine-readable code containing an equipment ID, not equipment details. |
| RPO | Recovery Point Objective: maximum acceptable age of data that may be lost after an incident. |
| RTO | Recovery Time Objective: maximum target time to restore service after an incident. |
| SRS | Software Requirements Specification. |
| Stase | Hospital clinical unit or department associated with a user or equipment location. |
| Technician | Internal technical user who manages assigned work, technical records, and maintenance schedules. |
| Work report | A damage, equipment-error, or other issue report linked to an asset. It is distinct from a loan request. |

### 1.4 References

| Reference | Owner/date | Status and use |
|---|---|---|
| Product Requirements Document, `docs/requirements/PRD.md` | Project stakeholders; 2026 | Informative source for product goals, MVP scope, and interview findings. |
| Permenkes No. 15 of 2023, *Pemeliharaan Alat Kesehatan di Fasilitas Pelayanan Kesehatan* | Ministry of Health, 2023; [BPK JDIH](https://peraturan.bpk.go.id/Details/249191/permenkes-no-15-tahun-2023) | Candidate normative source for maintenance; applicability and current status shall be checked by hospital compliance/IPSRS before operational configuration. |
| Kepdirjen Pelayanan Kesehatan No. HK.02.02/D/43649/2024, *Metode Kerja Pengujian dan/atau Kalibrasi Alat Kesehatan* | Ministry of Health, 2024; [Kemenkes JDIH](https://jdih.kemkes.go.id/documents/keputusan-direktur-jenderal-pelayanan-kesehatan-nomor-hk0202d436492024) | Candidate normative source for testing/calibration; current applicability shall be verified before configuration. |
| Permenkes No. 5 of 2026, *Perbekalan Kesehatan* | Ministry of Health, 2026; [Kemenkes JDIH](https://jdih.kemkes.go.id/documents/peraturan-menteri-kesehatan-nomor-5-tahun-2026) | Candidate regulatory reference; verify text, transitional provisions, and applicability with hospital compliance. |
| Permenkes No. 6 of 2026, *Rumah Sakit* | Ministry of Health, 2026; [Kemenkes JDIH](https://jdih.kemkes.go.id/documents/peraturan-menteri-kesehatan-nomor-6-tahun-2026) | Candidate reference for hospital requirements; equipment catalog shall be aligned to actual services and current rules, not inferred from an outdated hospital-class list. |
| TanStack Start documentation | TanStack; [Server Functions](https://tanstack.com/start/latest/docs/framework/react/guide/server-functions), [Server Routes](https://tanstack.com/start/latest/docs/framework/react/guide/server-routes) | Informative; Elysia remains the only application backend/API. |
| MDN, Secure Contexts | Mozilla; [Web Security](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) | Informative reference for secure-context requirements for camera and service-worker features. |

Regulatory references are not a claim of system compliance. Hospital compliance/IPSRS shall confirm current legal texts, device applicability, and written hospital policy before setting intervals.

### 1.5 Document Overview

Section 2 describes system context, users, constraints, assumptions, and requirement allocation. Section 3 contains uniquely identified functional, interface, quality, compliance, and implementation requirements. Section 4 defines verification evidence and traceability. Section 5 records unresolved deployment inputs. Requirement statements use “shall” for mandatory behavior; unresolved values are explicitly marked TBD and require an owner before production acceptance.

## 2. Product Overview

### 2.1 Product Perspective

The product is a single-hospital application on the project owner's physical Fedora Server. The current design uses three rootless Podman application containers managed with systemd/Quadlet: TanStack Start UI, Elysia API/backend, and PostgreSQL. Host services provide the reverse proxy, malware scanner, and backup scheduler. The UI and API share one HTTPS origin; the UI uses Elysia as its sole business backend and never connects directly to PostgreSQL. WhatsApp integration and separate backup storage remain operational prerequisites, not confirmed services.

```mermaid
flowchart TB
    accTitle: Hospital equipment management system context
    accDescr: Users access the single-origin UI/API; the API connects to PostgreSQL, file storage, WhatsApp, malware scanning, and a separate backup target.
    U[Admin, technician, clinician] -->|Internal HTTPS, one origin| RP[Host reverse proxy]
    RP --> UI[TanStack Start UI / PWA]
    UI -->|Same-origin API requests| API[Elysia API]
    API --> DB[(PostgreSQL)]
    API --> FS[(Host file volume)]
    API --> WA[WhatsApp API]
    DB --> BK[Encrypted daily backup]
    FS --> BK
    BK --> NAS[Separate backup target, unconfirmed]
    subgraph Host[Physical Fedora Server]
        RP
        subgraph Podman[Rootless Podman, systemd/Quadlet]
            UI
            API
            DB
        end
        FS
        SCAN[Malware scanner service]
        SCHED[Backup scheduler service]
    end
```

[Deployment overview: editable native diagram](../system-design/diagrams/deployment.drawio) · [PNG preview](../system-design/diagrams/deployment.png).

Mermaid provides the textual overview; the native draw.io deployment diagram is the editable graphical source for PNG previews.

The project owner/author owns design decisions and operational follow-up; named RS validators and institutional approval remain pending. Vendor personnel are recorded as external performers, with accountable internal technicians recording vendor work; vendor accounts and portal access are excluded.

### 2.2 Product Functions

- Register and authenticate employees against an injected dummy employee dataset, with employee-number verification and one-time activation.
- Apply separate admin, technician, and clinician permissions; all admins may perform IPSRS final loan approval, including Head of IPSRS.
- Maintain hospital equipment inventory, procurement, vendor references, location, status, and technical records.
- Generate and scan QR codes that resolve to equipment by unique ID.
- Provide cache-backed equipment/document viewing and encrypted offline report submission.
- Review, prioritize, assign, notify, track, complete, reject, and reopen equipment issue reports.
- Manage maintenance/calibration schedules, completion records, approvals for interval changes, and reminders.
- Request, approve, hand over, and return equipment loans with complete approval history.
- Upload and read PDF manuals/SOPs, including prior versions and offline cache behavior; attach allowed image files to reports.
- Provide role-appropriate histories, audit records, and an administrator dashboard with location/date filters.
- Export authorized inventory, issue reports, loans, and maintenance/calibration lists and results to CSV.

### 2.3 Product Constraints

- The system shall be installed separately for each hospital; multi-tenant operation is out of scope.
- The deployment shall use one HTTPS origin, TanStack Start + TypeScript for the UI, Elysia + TypeScript as the sole backend/API, PostgreSQL, and three rootless Podman application containers managed with systemd/Quadlet on the project owner's physical Fedora Server. Host services provide the reverse proxy, malware scanner, and backup scheduler.
- Offline functionality shall not authorize server-side actions. Loans and approvals require connectivity.
- QR codes shall encode only a unique equipment identifier.
- No patient record or patient-identifying data shall be a system data entity or cache payload.
- Calibration intervals shall be configured per equipment based on verified current regulation and written hospital policy, not a universal hard-coded interval.
- The demo workload profile is 1,000 synthetic assets, 10,000 operational records, 1,000 registered accounts, and 100 concurrent active users, exercised with k6. This is a test profile, not an RS capacity claim.
- The application shall provide mobile and desktop responsive interfaces. Camera access and PWA functionality require the internal HTTPS origin.
- Backup shall include database and file volume, run daily at 00:00, be encrypted, and target a separate hospital-owned backup destination. The target is unconfirmed; recovery tests shall run quarterly.

### 2.4 User Characteristics

| User class | Goals and context | Authorized scope |
|---|---|---|
| Admin / designated Head of IPSRS | Manage hospital-wide inventory and accounts, review/assign reports, oversee assets/dashboard, and perform final loan approval only within designated authority. | Admin functions across hospital. A designated Head IPSRS is a distinct appointment; ordinary admins cannot substitute. |
| Technician | Inspect equipment, handle assigned technical work, record maintenance/calibration, and manage technical schedules using responsive web UI. | Read technical history across stases; mutate progress only when assigned. Only technician assigned to related work/inspection may assess technical fitness. |
| Clinician | Find equipment, view permitted information/SOPs, scan QR, report issues, and request loans using an eligible stase/mandate. | Read basic inventory/location/fitness/SOP across stases; create reports and online loans. No unrestricted technical notes, audit, employee contacts, or private reports. |
| Head of stase | Clinician with approval responsibility for assets currently used by own stase. | Approve only within scope; head's own loan requires designated Head IPSRS final approval. |
| All active employees | Request online loans for own active stase or explicit management mandate. | Common loan capability, not role inheritance; inactive-stase accounts retain basic access but unit transactions wait for eligibility. |

The initial user-facing language, accessibility accommodations beyond stated criteria, and training materials require hospital confirmation before acceptance testing.

### 2.5 Assumptions and Dependencies

| Assumption/dependency | Owner | Impact if false / required action |
|---|---|---|
| Project owner has a physical Fedora Server with 40 GB free storage; total capacity, CPU/RAM, and expansion are unknown. | Project owner | Confirm available resources and measured capacity before deployment acceptance. |
| Rootless Podman and systemd/Quadlet are the chosen application-container runtime on the host. | Project owner | Three app containers are planned; host service and network readiness still require validation. |
| Hospital IT supplies trusted internal HTTPS, reverse proxy configuration, and supported-device certificate trust. | Hospital IT (unconfirmed) | Camera/PWA access or deployment may fail; validate before DEMO completion. |
| Hospital supplies current dummy employee data with employee number, active status, role, and stase. | Hospital IT / HR (unconfirmed) | Registration and role assignment cannot be validated; define an approved refresh process. |
| Admin can deliver activation codes and temporary passwords through an internal channel. | Admin / IT (unconfirmed) | Account activation or reset cannot complete; establish channel and handling procedures. |
| WhatsApp API credentials and outbound server access are available. | Hospital IT (unconfirmed) | Technician WhatsApp notifications fail; in-app task remains authoritative. |
| IPSRS/compliance validates applicable calibration rules and hospital policies. | IPSRS / compliance (unconfirmed) | Incorrect intervals or reminders may be configured. |
| Hospital supplies asset, location, vendor, PDF, and schedule data. | IPSRS / asset management (unconfirmed) | Inventory and document coverage will be incomplete. |
| Separate backup target, malware scanner, and required operational services are available and validated. | Project owner / hospital IT (unconfirmed) | DEMO completion is blocked until prerequisites and recovery evidence pass. |
| Production policies for retention, password policy, activation distribution, employee data refresh, and key custody are approved. | Hospital stakeholders | Production acceptance remains blocked where policies are required. |

### 2.6 Apportioning of Requirements

| Subsystem / release | Allocated requirements | Status |
|---|---|---|
| UI/PWA | Responsive role-specific screens, QR scan, cache display, report queue, PDF reader, status feedback | MVP |
| Elysia API | Authentication, authorization, inventory, reports, assignments, schedule, loan approvals, notification dispatch, audit | MVP; only backend/API |
| PostgreSQL | Accounts/employee projection, assets, locations, reports, schedules, loans, documents metadata, audit, notification state | MVP; physical schema for technical design |
| File volume | Uploaded PDFs and optional JPEG/PNG/WebP report photos with controlled access | MVP |
| WhatsApp integration | Technician task summary after assignment; delivery outcome visible to admin | MVP; provider access unconfirmed |
| Deployment/operations | Three rootless Podman application containers with systemd/Quadlet, host reverse proxy/scanner/backup scheduler, one HTTPS origin, daily encrypted backup | MVP design; prerequisites unconfirmed |
| Deferred | Official employee database integration, vendor accounts/portal, predictive analytics, other hospital-system integrations | Out of scope for this release |

## 3. Requirements

Requirements use unique IDs. Verification methods: **Test**, **Analysis**, **Inspection**, or **Demonstration**. TBD items remain open design or acceptance inputs and shall not be presented as verified facts.

### 3.1 External Interfaces

#### 3.1.1 User Interfaces

- The UI shall expose separate navigation and actions for admin, technician, clinician, and stase-limited approver permissions.
- Clinician QR, equipment detail, and report flows shall be usable on a phone. Admin dashboard and inventory management shall be usable on a desktop browser.
- The QR scanner shall request camera permission only after user action and shall offer manual equipment-ID entry when camera use is unavailable.
- Offline, stale-cache, queued, failed, and server-confirmed states shall be distinguishable. Pending report queue content shall be visible after an online login unlocks it.
- Document viewing shall support PDF page navigation/swipe and zoom on supported phones and desktop browsers.
- User-interface language is TBD; the SRS document language is English.

#### 3.1.2 Hardware Interfaces

- The application shall use a phone or computer camera through browser-supported camera APIs for QR scanning.
- The application shall support current phones and desktop computers capable of running the supported browsers; exact device models are TBD.
- The host shall provide persistent storage for PostgreSQL and uploaded files; backup storage shall be separate from the application host.

#### 3.1.3 Software Interfaces

| Interface | Direction / protocol | Data and behavior | Failure behavior |
|---|---|---|---|
| Browser UI to Elysia API | HTTPS, same origin | Authenticated API operations for all system data and actions. UI uses Elysia as its sole business backend; contract and endpoint schemas are defined during API design. | Return explicit authorization, validation, connectivity, and server errors; do not silently discard queued reports. |
| Elysia to PostgreSQL | Internal application-container network | Persistent transactional application data. UI has no direct database access. | Failed writes shall not be represented as successful to users. |
| Elysia to WhatsApp API | Server outbound connection; provider-specific API | Task summary: equipment ID/name, location, report summary, priority, and task link. | Preserve task in application; record delivery failure and allow admin retry. Provider, message template, and retry limits are TBD. |
| Elysia to host file volume | Server-side filesystem | PDF manuals/SOPs and JPEG/PNG/WebP issue-report photos, each at most 100 MB. | Detect content type; quarantine until local malware scan succeeds. If scanning is unavailable or fails, do not publish. Reject disallowed or oversized files clearly; retain existing valid versions. |
| Backup job to NAS/media | Encrypted transfer or encrypted backup artifact | Database and file volume, daily at 00:00. | Record job success/failure; alert/route failure according to hospital operations policy (channel TBD). |
| Self-hosted CAPTCHA | Internal service/interface | Registration challenge; additional challenge after repeated failed logins. | Deny protected action when challenge cannot be verified. Threshold and challenge accessibility policy are TBD. |

### 3.2 Functional

#### 3.2.1 Accounts, Authentication, and Authorization

**REQ-FUNC-001 — Employee registration and activation**
- **Statement:** The system shall activate a registration only when the submitted employee number matches an active record in the injected employee dataset and the applicant supplies a valid single-use activation code linked to that employee number.
- **Rationale:** Prevent unverified account creation and derive access from hospital employment data.
- **Acceptance Criteria:** The code expires after 10 minutes; no more than five validation attempts are accepted per code; a used or expired code is rejected; successful activation consumes the code; role and stase are derived from the employee record. Registration includes employee number, phone number, username, password, and password confirmation; email is optional.
- **Verification Method:** Test.
- **More Information:** Admin issues the code in the application and delivers it through an internal channel. Code delivery channel and employee-dataset refresh are deployment policies to define.

**REQ-FUNC-002 — Login and password reset**
- **Statement:** The system shall authenticate users with username and password and support admin-initiated temporary-password reset.
- **Rationale:** Provide the agreed employee login and recovery process without requiring email.
- **Acceptance Criteria:** A temporary password is delivered through an internal channel, expires after 24 hours, and must be changed before other features are available; an account with an invalid or expired status cannot authenticate; email is not used as a login, activation, or reset channel.
- **Verification Method:** Test.
- **More Information:** Password policy and recovery audit fields remain TBD and require approval before production.

**REQ-FUNC-003 — Login abuse controls**
- **Statement:** The system shall rate-limit login attempts and require self-hosted CAPTCHA after repeated failed attempts.
- **Rationale:** Reduce automated credential guessing while keeping infrastructure self-hosted.
- **Acceptance Criteria:** Repeated failures trigger a CAPTCHA; valid CAPTCHA permits another bounded attempt; rate-limited requests do not authenticate; thresholds and lockout duration remain security design inputs.
- **Verification Method:** Test and Inspection.

**REQ-FUNC-004 — Role and stase authorization**
- **Statement:** The system shall enforce authorization on the server for every protected operation using one primary role per account and any explicitly assigned, scoped approval privilege.
- **Rationale:** Keep role boundaries enforceable and prevent UI-only access control.
- **Acceptance Criteria:** Roles are admin, technician, or clinician; role/stase/status derive from controlled employee data; partial updates never infer inactivity from missing rows. Status/role/stase changes invalidate sessions atomically. Inactive-stase employees retain basic access, but transactions require eligible active stase or mandate. All active employees may borrow online for own active stase or management mandate, not as role inheritance. Head-of-stase approval is scoped to current using stase. A request by a head of stase requires designated Head IPSRS final approval; skip only a stage where that head would otherwise self-approve. If no active designated/acting Head IPSRS exists, request waits; ordinary admin cannot bypass. Admin does not inherit technician/clinician functions; unauthorized API calls are rejected.
- **Verification Method:** Test and Analysis.

**REQ-FUNC-005 — Account administration and deactivation**
- **Statement:** Admin shall create, update, and deactivate user accounts and initiate password resets.
- **Rationale:** Maintain current access while preserving historical attribution.
- **Acceptance Criteria:** Admin can search and create accounts, update email/phone details, initiate a temporary-password reset, and deactivate an account; deactivation blocks future access but preserves reports, approvals, work history, and audit attribution; permanent deletion is not available for accounts with historical activity.
- **Verification Method:** Test.



#### 3.2.2 Inventory, QR, and Offline Cache

**REQ-FUNC-006 — Equipment inventory**
- **Statement:** Admin shall manage asset identity, category, location, vendor, procurement, and lifecycle status; technicians shall manage authorized technical records without changing asset identity, vendor, procurement, or organizational ownership; clinicians shall have read-only authorized equipment access.
- **Rationale:** Maintain clear ownership of administrative and technical data.
- **Acceptance Criteria:** Create a permanent UUID/QR. Only name and medical/supporting category are required initially; location, responsible unit, and current using unit may be null. Incomplete assets remain visible but cannot be approved/handed over until responsible unit, known actual room, and fit technical assessment exist. Lifecycle is active/inactive/disposed; disposed is final. Fitness is not_assessed/fit/unfit and only an assigned technician can assess it. Room moves do not alter organizational units. Provided serial is unique.
- **Verification Method:** Test and Inspection.
- **More Information:** Further equipment attributes and required reference data shall be agreed with IPSRS before migration.


**REQ-FUNC-007 — QR creation and lookup**
- **Statement:** The system shall generate a QR code for each asset containing only its unique inventory identifier and shall resolve that identifier to authorized equipment information.
- **Rationale:** Enable fast scanning without embedding changeable or sensitive details in labels.
- **Acceptance Criteria:** Scanning a valid QR opens the corresponding equipment page; online lookup uses current server data; unknown IDs return a clear not-found state; scanning supports manual ID entry when the camera is unavailable; clinician flow offers the report form.
- **Verification Method:** Test and Demonstration.
**REQ-FUNC-008 — Offline equipment and document cache**
- **Statement:** The client shall cache previously accessed equipment data and opened documents for limited offline viewing and update cache asynchronously when connectivity returns.
- **Rationale:** Support equipment lookup in areas with intermittent connectivity.
- **Acceptance Criteria:** Cached equipment is matched only by exact QR/inventory ID; cached-data update time is displayed; data older than 30 days creates a system log event only, without a user warning; cache remains available for offline viewing until logout or storage eviction; cache refresh does not block other use; offline data does not authorize borrowing or approvals; cache eviction under storage pressure shall not delete pending report queue data.
- **Verification Method:** Test and Demonstration.
- **More Information:** On logout, non-queue inventory and document cache is deleted. Browser storage behavior and device-specific limits shall be documented during implementation.

**REQ-FUNC-009 — Offline report queue**
- **Statement:** A clinician shall be able to prepare an issue report offline for a known asset and retain it in encrypted local storage until the server acknowledges receipt.
- **Rationale:** Prevent report loss when hospital connectivity fails.
- **Acceptance Criteria:** The queue stores report fields and optional photo encrypted per account; entries remain after logout and app restart but require a subsequent online login to unlock; an already unlocked session can queue and send after connectivity returns; other accounts cannot view or send the ciphertext; entries are not deleted before server acknowledgement has been persisted locally; failed sends show failure and allow manual retry; successful retry with the same idempotency identity creates one server report only; expired sessions lock queue access without removing entries; non-queue cache is cleared on logout.
- **Verification Method:** Test, Security Analysis, and Demonstration.
- **More Information:** Keys are protected server-side by a master key and available in browser memory only during an unlocked session. Password reset must preserve recovery of pending data. Platform browser clear-data, OS eviction, device loss, or storage failure cannot be guaranteed against; request persistent storage, detect quota/write failures, and report local save success only after a successful write. Queue conflict policy and compromised-device threat model require further security design. No patient data is permitted in the queue.

#### 3.2.3 Reports, Work Assignment, and Notifications

**REQ-FUNC-010 — Issue report submission**
- **Statement:** A clinician shall submit a damage, equipment-error, or other issue report linked to an equipment record.
- **Rationale:** Provide traceable intake from equipment location.
- **Acceptance Criteria:** Report includes asset ID, reporter, employee-derived stase/location, creation time, type, and required description; photo is optional; report is submitted online or queued offline; loan requests are separate and cannot be submitted offline; no patient-data field is provided.
- **Verification Method:** Test.

**REQ-FUNC-011 — Review, priority, assignment, and status**
- **Statement:** Admin shall review and prioritize reports, assign handling to an internal technician or record a vendor as external performer, and manage report disposition; an accountable internal technician shall record vendor work; assigned technicians shall update progress and mark work complete.
- **Rationale:** Make ownership and resolution status visible.
- **Acceptance Criteria:** Admin sets priority to low, medium, high, or critical; report statuses are new, reviewed, assigned, under repair, completed, or rejected; only assigned technicians update progress, estimated completion, and work-complete result unless explicitly authorized; an internal technician records vendor evidence and outcomes; admin can reject or reopen a report; every status/assignment change records actor, timestamp, and note; reopening preserves prior assignment history and requires a new assignment before further progress.
- **Verification Method:** Test and Inspection.

**REQ-FUNC-012 — In-app and WhatsApp notifications**
- **Statement:** The system shall notify admins in-app of new reports and send a WhatsApp task summary to the responsible technician when admin assigns a task.
- **Rationale:** Route new work to reviewers and technicians through agreed channels.
- **Acceptance Criteria:** Assignment message includes equipment ID/name, location, report summary, priority, and task link; task remains available in the application regardless of WhatsApp delivery; delivery outcome and failure are visible to admin; admin can retry a failed notification; notification retries shall not create duplicate tasks.
- **Verification Method:** Test and Demonstration.
- **More Information:** WhatsApp provider, credentials, outbound network access, template, and retry limits are deployment prerequisites.

#### 3.2.4 Maintenance and Calibration

**REQ-FUNC-013 — Maintenance and calibration schedules**
- **Statement:** Technicians shall create and update technical schedules and record maintenance/calibration outcomes; admin shall approve technician-proposed interval changes.
- **Rationale:** Track service obligations and preserve approval control over recurring intervals.
- **Acceptance Criteria:** A schedule is linked to one asset and records activity type, due date/interval, responsible party, outcome, completion date, and applicable evidence/notes; any technician may create/change schedules and record schedule results, with every schedule change audited; technician-proposed interval changes require admin approval; approval/rejection records approver, timestamp, reason, previous value, new value, and effective date; equipment may be marked fit or unfit for use.
- **Verification Method:** Test and Inspection.
- **More Information:** IPSRS establishes per-asset intervals from currently applicable rules and written hospital policy. The system shall not impose a universal interval.

**REQ-FUNC-014 — Maintenance reminders**
- **Statement:** The system shall generate reminders for an asset's responsible technician and admin at H-30, H-15, H-7, H-5, H-3, H-1, and due date.
- **Rationale:** Support timely maintenance and calibration.
- **Acceptance Criteria:** Each configured reminder is generated once for the relevant due date and recipient; reminders link to the asset/schedule; completion or schedule change cancels obsolete future reminders; reminder generation is auditable.
- **Verification Method:** Test and Analysis.
- **More Information:** In-app notifications are the baseline channel; any additional channel, including WhatsApp for reminders, requires an operational decision.

#### 3.2.5 Loans and Approvals

**REQ-FUNC-015 — Loan request and approval**
- **Statement:** A clinician shall submit an online loan request for an asset, and the system shall route required approvals to the current using unit head first when the asset is in use, then to any admin for final IPSRS approval; unused assets route directly to admin.
- **Rationale:** Ensure loans are checked against current unit use and final asset availability.
- **Acceptance Criteria:** Request includes asset, requester, requesting unit, purpose, and requested handover/due dates; request is rejected while offline; a change in current using unit invalidates approvals and restarts the applicable route; material request changes to asset, borrower, unit, or dates cancel the old request and require a new one; applicant or admin may cancel before handover, with reason and audit for admin cancellation; rejection or cancellation cannot be resurrected. Final admin approval atomically rechecks current state and creates an exclusive reservation until handover or cancellation; handover revalidates constraints. Request dates are recorded but do not create future calendar reservations; at most one outstanding reservation or active loan may exist per asset. New or unreviewed issue reports hold new approval/handover until review; report submission alone does not mark an asset unfit. Existing loans are not automatically returned.
- **Verification Method:** Test.
- **More Information:** A current using-unit head approval is required only when the asset is recorded in use; any admin account may perform the final IPSRS approval.

**REQ-FUNC-016 — Loan handover, return, and overdue tracking**
- **Statement:** Admin shall record equipment handover and return, including condition, and the system shall track active and overdue loans.
- **Rationale:** Preserve custody and asset condition across the complete loan cycle.
- **Acceptance Criteria:** Handover records asset, borrower, date/time, due date, condition, and recording admin; return records date/time, condition, and recording admin; dashboards/history distinguish pending approval, active, returned, and overdue requests; records are not silently overwritten.
- **Verification Method:** Test and Inspection.

#### 3.2.6 Documents, History, and Dashboard

**REQ-FUNC-017 — Manuals, SOPs, and report photos**
- **Statement:** Authorized admin and technician users shall upload PDF manuals/SOPs; clinicians shall attach JPEG/PNG/WebP photos to issue reports; authorized users shall view documents in an in-application reader.
- **Rationale:** Provide controlled access to equipment instructions and report evidence.
- **Acceptance Criteria:** Documents link to an asset and document type; reader supports page navigation/swipe and zoom on phone and desktop; missing documents have a visible completeness state; previous versions remain available with effective date; each file is at most 100 MB; new files are quarantined until local malware scanning succeeds; unscanned or failed-scan content is not published or exposed to readers/cache; newly opened approved documents may be cached automatically; document cache expires after 30 days, is evicted under storage pressure, and is removed at logout.
- **Verification Method:** Test and Demonstration.
- **More Information:** Allowed types are PDF for manuals/SOPs and JPEG/PNG/WebP for photos; validate content, not filename or browser MIME alone. Malware scanner availability and production retention require operational validation.

**REQ-FUNC-018 — Role-specific history**
- **Statement:** The system shall provide history filtered by each user's role and authorization scope.
- **Rationale:** Give users relevant history without exposing unrelated records.
- **Acceptance Criteria:** Admin sees hospital-wide equipment/report history; technician sees technical history and work within authorized scope; clinician sees scanned equipment, location, permitted actions/history, and own reports; history can be filtered by equipment, location/stase, status, event type, and date range; authorization is enforced by the API.
- **Verification Method:** Test.

**REQ-FUNC-019 — Administrator dashboard**
- **Statement:** The admin dashboard shall summarize equipment and operational metrics with location/stase and date-range filters.
- **Rationale:** Support oversight and prioritization.
- **Acceptance Criteria:** Dashboard includes asset counts by medical/supporting category, assets reported as problematic, assets under repair, maintenance/calibration due, active loans, overdue loans, and pending approvals; each metric's definition and date basis are documented; filters return consistent results with underlying records.
- **Verification Method:** Test and Analysis.

**REQ-FUNC-020 — Audit trail**
- **Statement:** The system shall retain attributable history for changes to accounts, assets, reports, assignments, schedules, interval approvals, loans, and document versions.
- **Rationale:** Support accountability and operational review.
- **Acceptance Criteria:** Each event records actor, timestamp, entity, action, and before/after values or an equivalent change description where applicable; ordinary users cannot edit or delete audit events; account deactivation does not remove event attribution; retention follows hospital-approved policy.
- **Verification Method:** Test, Inspection, and Security Analysis.
- **More Information:** Numeric retention period and authorized audit viewers are TBD before production.

**REQ-FUNC-021 — Authorized CSV exports**
- **Statement:** Admin shall export inventory, issue reports, loans, and maintenance/calibration lists and results as CSV.
- **Rationale:** Support authorized operational reporting without exposing unnecessary or unsafe data.
- **Acceptance Criteria:** Admin can apply authorized filters; export includes only data the requesting admin is authorized to access and the minimum fields needed for the selected report; employee contact, secrets, and unrelated private data are excluded; cells are safe against spreadsheet formula injection; export action and selected report/filters are auditable.
- **Verification Method:** Test, Security Analysis, and Inspection.

### 3.3 Quality of Service

#### 3.3.1 Performance

**REQ-PERF-001 — Capacity and response time**
- **Statement:** The demo test profile shall exercise 1,000 synthetic assets, 10,000 operational records, 1,000 registered accounts, and 100 concurrent active users using k6 while measuring the response-time targets below.
- **Rationale:** Establish a reproducible demo workload, not a claim about actual RS sizing.
- **Acceptance Criteria:** Under the recorded mixed read/write k6 workload, p95 server/API response time is no more than 2 seconds for equipment reads and no more than 3 seconds for online report submission; QR resolution from a local cache does not require a server response; dataset size and workload are recorded in evidence. File-size boundary is tested separately.
- **Verification Method:** Load Test and Analysis.
- **More Information:** This synthetic profile does not establish RS capacity. Host CPU/RAM and representative RS workload remain unknown.

**REQ-PERF-002 — Upload size**
- **Statement:** The system shall accept individual permitted upload files up to 100 MB and reject larger files before reporting success.
- **Rationale:** Set a shared initial ceiling for PDFs and optional report photos.
- **Acceptance Criteria:** A valid 100 MB file can be uploaded within configured resource limits; a file exceeding 100 MB is rejected with an actionable message; failed uploads do not create a complete document/photo record.
- **Verification Method:** Test.

#### 3.3.2 Security

**REQ-SEC-001 — Transport and secrets**
- **Statement:** All browser-to-application traffic shall use internal HTTPS, and integration secrets shall remain on the server.
- **Rationale:** Protect credentials and internal operational data in transit.
- **Acceptance Criteria:** HTTP is redirected or denied; cookies/tokens use secure settings appropriate to the chosen session design; API/WhatsApp secrets are absent from browser bundles and responses; PostgreSQL is reachable only from authorized container/network paths.
- **Verification Method:** Security Test and Inspection.

**REQ-SEC-002 — Password protection and sessions**
- **Statement:** The system shall never store passwords in plaintext and shall invalidate sessions for deactivated accounts and password resets.
- **Rationale:** Reduce credential exposure and terminate obsolete access.
- **Acceptance Criteria:** Stored credentials use a current password-hashing scheme; password reset forces password change before other features and temporary password expires after 24 hours; deactivated accounts and reset sessions are denied; idle sessions expire after 30 minutes and absolute session lifetime is 12 hours.
- **Verification Method:** Security Analysis and Test.

**REQ-SEC-003 — Authorization and validation**
- **Statement:** The backend shall authorize every read and mutation and validate untrusted input, uploaded files, and resource identifiers.
- **Rationale:** Prevent role bypass, unauthorized data access, and unsafe file handling.
- **Acceptance Criteria:** Negative tests cover cross-role access, cross-stase approval, guessed IDs, invalid state transitions, oversized files, and disallowed file types; no sensitive operation relies only on client-side checks.
- **Verification Method:** Security Test.

**REQ-SEC-004 — Local data and privacy**
- **Statement:** The application shall not store patient data; offline report queue content shall be encrypted per account, survive logout and app restart subject to platform storage limits, and require a subsequent online login to unlock.
- **Rationale:** Limit local disclosure while preserving unsent reports.
- **Acceptance Criteria:** No patient data fields exist; queue ciphertext remains after logout/restart and is readable/sendable only after online login; password reset does not destroy recovery; another account cannot read or send it; non-queue cache is deleted on logout; logs and analytics exclude patient identifiers, passwords, activation codes, and secret values. Platform clearing, eviction, device loss, and quota failure are outside durability guarantees and must produce truthful failure status.
- **Verification Method:** Security Test and Inspection.
- **More Information:** Browser key-management details and compromised-device threat model require security design approval.

**REQ-SEC-005 — CAPTCHA and abuse resistance**
- **Statement:** The system shall use a self-hosted CAPTCHA during registration and after repeated failed logins, in addition to login rate limiting.
- **Rationale:** Reduce automated misuse without relying on an external CAPTCHA service.
- **Acceptance Criteria:** Registration cannot complete without valid CAPTCHA; repeated login failures activate CAPTCHA; rate limiting remains effective when CAPTCHA is solved; challenge and rate-limit configuration is documented.
- **Verification Method:** Security Test.

#### 3.3.3 Reliability

**REQ-REL-001 — Offline report durability and idempotency**
- **Statement:** The client/server synchronization path shall preserve queued reports until server acknowledgement is durably persisted locally and prevent duplicate server reports on retry.
- **Rationale:** Avoid data loss or duplicate work during network interruption.
- **Acceptance Criteria:** Tests cover intermittent connectivity, app restart, logout/login, expired session, server rejection, timeout after server commit, manual retry, and duplicate delivery; an acknowledged queue entry is removed only after acknowledgement is persisted locally. Browser/OS clearing, eviction, device loss, and unavailable storage are outside platform durability guarantees; local success is reported only after write confirmation.
- **Verification Method:** Fault-injection Test.

**REQ-REL-002 — Graceful offline operation**
- **Statement:** When disconnected, the client shall continue only supported cache viewing and report queue operations and shall clearly reject network-dependent borrowing/approval actions.
- **Rationale:** Prevent false success for operations that require current availability and authority checks.
- **Acceptance Criteria:** Offline equipment/document view indicates cached update time; report queue remains usable; loan and approval actions cannot be represented as submitted or approved; asynchronous cache refresh reconciles after connectivity returns.
- **Verification Method:** Test and Demonstration.

**REQ-REL-003 — Backup and restore**
- **Statement:** The deployment shall create an encrypted backup of PostgreSQL and the file volume daily at 00:00 to a separate hospital-owned target and complete a restoration test quarterly.
- **Rationale:** Recover asset, report, and document data after loss or corruption.
- **Acceptance Criteria:** Backup artifact includes database and file data from a consistent recoverable point; backup success/failure is recorded; restoration test verifies record and file integrity; achieved RPO is no more than 24 hours and RTO no more than 8 hours in the test scenario. Separate target and backup operations must be validated.
- **Verification Method:** Inspection, Test, and Demonstration.
- **More Information:** Backup target, retention, key custody, and exact restoration runbook remain unconfirmed with hospital IT.

#### 3.3.4 Availability

**REQ-AVAIL-001 — Monthly service availability**
- **Statement:** The production service shall achieve at least 99.5% availability per calendar month, counting planned maintenance as unavailable time.
- **Rationale:** Define a user-visible service expectation for the hospital deployment.
- **Acceptance Criteria:** Availability is measured from an external hospital-network health check of login/API readiness; monthly availability is at least 99.5%; monitoring reports total and planned downtime separately while including both in the target calculation.
- **Verification Method:** Analysis and Inspection.
- **More Information:** Monitoring probe location and maintenance notification procedure are deployment decisions.

#### 3.3.5 Observability

**REQ-OBS-001 — Operational logs and metrics**
- **Statement:** The deployment shall record operational events needed to diagnose authentication, cache staleness, report synchronization, status changes, notification delivery, maintenance reminders, loans, and backup execution.
- **Rationale:** Provide evidence of system behavior and support incident response.
- **Acceptance Criteria:** Logs include timestamp, event type, outcome, and correlation identifier where applicable; cache older than 30 days creates a log event only, not a user-facing warning; credentials, activation codes, integration secrets, and patient data are excluded; report sync logs distinguish queued, failed, retried, and server-acknowledged states.
- **Verification Method:** Inspection and Test.
- **More Information:** Log retention, alert recipients, metrics dashboard ownership, and trace sampling are TBD with hospital IT.

### 3.4 Compliance

**REQ-COMP-001 — Configurable regulatory maintenance basis**
- **Statement:** The system shall allow per-asset maintenance/calibration schedules to be configured using rules verified as applicable by hospital IPSRS/compliance and the hospital's written policy.
- **Rationale:** Avoid incorrect universal intervals and support traceable local decisions.
- **Acceptance Criteria:** Schedule records identify the source/policy, reason, effective date, approving admin, and history of changes; an unverified source is not presented as an automatically enforced legal interval; applicable legal text is reviewed before go-live and periodically by the hospital owner.
- **Verification Method:** Inspection and Analysis.
- **More Information:** References in §1.4 are candidate sources and require current-status/application review. The system does not certify regulatory compliance automatically.

**REQ-COMP-002 — Retention and audit policy**
- **Statement:** The demo shall retain business and audit records without automatic deletion; production shall retain records according to a hospital-approved policy and shall not permanently delete account history through deactivation.
- **Rationale:** Preserve traceability without inventing production retention periods.
- **Acceptance Criteria:** Demo operational logs and daily encrypted backups are retained for 30 days; business and audit records are not automatically deleted; demo dataset reset requires explicit operator action outside ordinary UI. Production retention classes, durations, legal holds, key custody, and authorized deletion process require hospital approval; deactivation preserves attribution.
- **Verification Method:** Inspection and Test.

### 3.5 Design and Implementation

#### 3.5.1 Installation

**REQ-INST-001 — Hospital deployment**
- **Statement:** The application shall be installable on the project owner's physical Fedora Server as three rootless Podman application containers managed with systemd/Quadlet: TanStack Start UI, Elysia API, and PostgreSQL.
- **Rationale:** Match the current self-hosted deployment design.
- **Acceptance Criteria:** Deployment configuration separates infrastructure-specific values and secrets from operational settings; host reverse proxy exposes UI/API through one internal HTTPS origin; database is not publicly exposed; installation and rollback procedures are documented.
- **Verification Method:** Demonstration and Inspection.
- **More Information:** Server has 40 GB free storage; total capacity, CPU/RAM, expansion, reverse proxy, TLS trust/domain, scanner, and network readiness are unknown or unconfirmed.

**REQ-INST-002 — Deployment configuration**
- **Statement:** Each hospital installation shall maintain its own infrastructure configuration; operational settings such as stase, roles, schedule, and approval policy shall be managed in the application by authorized users.
- **Rationale:** Support separately installed hospital instances without speculative plugin architecture.
- **Acceptance Criteria:** Deployment secrets and infrastructure endpoints are not editable by ordinary application users; operational changes are authorized and audited; no multi-tenant data partition is required.
- **Verification Method:** Inspection and Test.

#### 3.5.2 Build and Delivery

**REQ-BUILD-001 — Reproducible release artifacts**
- **Statement:** Release artifacts shall identify application version and build provenance and shall be deployable to the hospital environment without exposing secrets in the image.
- **Rationale:** Support safe release, rollback, and incident diagnosis.
- **Acceptance Criteria:** Release notes identify UI/API versions and database migration requirements; deployment can report running versions; build and dependency procedures are documented; secret scanning is applied to release configuration.
- **Verification Method:** Inspection and Demonstration.

#### 3.5.3 Distribution

**REQ-DIST-001 — Single-hospital topology**
- **Statement:** Each hospital shall operate a separate application/database deployment with locally stored application data and separately stored backups.
- **Rationale:** Preserve hospital ownership and isolate operational data.
- **Acceptance Criteria:** No cross-hospital access path exists; local services use the agreed one-origin HTTPS ingress; backup destination is separate from the application server.
- **Verification Method:** Inspection and Security Test.

#### 3.5.4 Maintainability

**REQ-MAINT-001 — Operational documentation**
- **Statement:** The delivered system shall include installation, configuration, backup/restore, account administration, and incident troubleshooting instructions.
- **Rationale:** Allow hospital IT and IPSRS to operate the installation.
- **Acceptance Criteria:** A hospital operator who did not build the system can follow the documented procedure to deploy a test instance, verify a backup, and restore it; documents identify environment-specific values and responsible owners.
- **Verification Method:** Demonstration and Inspection.

#### 3.5.5 Reusability

No reusable cross-hospital plugin framework is required. Integration adapters shall be added only when a genuinely different hospital service needs one. Any later adapter must preserve the Elysia API as the sole backend boundary.

#### 3.5.6 Portability

**REQ-PORT-001 — Supported client browsers**
- **Statement:** The user interface shall support the two latest stable browser versions of Chrome and Safari on their supported desktop/mobile operating systems.
- **Rationale:** Cover the agreed PC and personal-phone usage without a native app dependency.
- **Acceptance Criteria:** Acceptance tests cover Chrome on supported desktop/Android devices and Safari on supported Apple devices; QR scanning and offline behavior are tested on each supported browser family; exact minimum OS/device versions are recorded before pilot.
- **Verification Method:** Test and Demonstration.

#### 3.5.7 Cost

No monetary budget or license ceiling has been specified. The project owner shall confirm server, storage, backup-media, and WhatsApp operating costs before DEMO completion and production deployment.

#### 3.5.8 Deadline

Launch date, delivery milestones, and pilot schedule are TBD. The project owner shall approve these before implementation planning is baselined.

#### 3.5.9 Proof of Concept

No separate proof-of-concept phase has been requested. Camera/QR, encrypted offline queue recovery, the synthetic k6 load profile, WhatsApp delivery, malware-scanner gating, and restore behavior shall be verified in applicable test environments; DEMO completion remains subject to §4.1.

#### 3.5.10 Change Management

**REQ-CM-001 — Application and data changes**
- **Statement:** Production releases and data migrations shall be versioned, reviewed, documented, and reversible where technically feasible.
- **Rationale:** Limit risk to operational inventory and audit history.
- **Acceptance Criteria:** Each release identifies changes, migration steps, backup prerequisite, and rollback/forward-recovery procedure; changes to operational policy or calibration intervals record approver, reason, and effective date.
- **Verification Method:** Inspection and Demonstration.

### 3.6 AI/ML

No AI or machine-learning capability is in scope. No ML-specific requirements apply.

## 4. Verification

Verification shall include positive and negative role/access cases, online and offline paths, browser/device coverage, regulatory/configuration inspection, synthetic k6 load tests, security tests, and backup restoration evidence. Test datasets shall use synthetic employee and equipment data and shall not contain patient data. No evidence is recorded as passed until actually produced.

| Requirement ID | Verification Method | Test/Artifact Link | Status | Evidence |
|---|---|---|---|---|
| REQ-FUNC-001–005 | Test / Security test | TBD | Planned | Registration, activation expiry/attempts, reset, role matrix |
| REQ-FUNC-006–009 | Test / Demonstration | TBD | Planned | Inventory CRUD, QR, cache freshness, offline queue, retry/idempotency |
| REQ-FUNC-010–012 | Test / Demonstration | TBD | Planned | Report lifecycle, assignment, vendor internal recording, WhatsApp failure/retry |
| REQ-FUNC-013–014 | Test / Inspection | TBD | Planned | Schedule approval, reminder dates, policy source trace, audited technician schedule changes |
| REQ-FUNC-015–016 | Test | TBD | Planned | Approval routing, exclusive reservation, cancellation/invalidation, handover, return, overdue |
| REQ-FUNC-017–020 | Test / Inspection | TBD | Planned | File type/quarantine/scan gating, role histories, dashboard filters, audit integrity |
| REQ-FUNC-021 | Test / Security Analysis / Inspection | TBD | Planned | Authorized filters, least-data fields, formula-injection safety, export audit trace |
| REQ-PERF-001–002 | Load test / Test | TBD | Planned | Synthetic k6 profile, p95, file-size boundary |
| REQ-SEC-001–005 | Security test / Analysis | TBD | Planned | HTTPS, server authorization, secret handling, queue protection, negative export permissions |
| REQ-REL-001–003 | Fault-injection test / Restore test | TBD | Planned | Offline retries, interruption, backup/restore RPO/RTO |
| REQ-AVAIL-001 / REQ-OBS-001 | Analysis / Inspection | TBD | Planned | Monthly availability calculation, logs and redaction |
| REQ-COMP-001–002 | Inspection / Analysis | TBD | Planned | Approved sources, demo/production retention distinction, change traceability |
| REQ-INST-001–002 / REQ-DIST-001 | Deployment demonstration / Security test | TBD | Planned | Rootless Podman/Quadlet topology, one HTTPS origin, isolation, backup separation |
| REQ-BUILD-001 / REQ-MAINT-001 / REQ-CM-001 | Inspection / Demonstration | TBD | Planned | Release provenance, operator runbooks, migration/rollback |
| REQ-PORT-001 | Browser/device test | TBD | Planned | Chrome and Safari, QR and offline behavior |

Acceptance thresholds are those stated in Section 3. A requirement is not accepted solely because its UI exists; the specified negative, recovery, permission, and audit paths must also pass.

### 4.1 Demo Completion Gate

The DEMO is not complete until all operational prerequisites and verification evidence are fulfilled. These include a separate backup target with successful restore evidence; trusted internal HTTPS on supported devices; working WhatsApp API delivery; malware scanning and quarantine gating; measured resource/load, security, and restore evidence; and relevant IPSRS, hospital IT, and user validation. No simulated WhatsApp success or unverified validation counts. Validators and several infrastructure services remain unconfirmed; the project owner/author owns follow-up and records actual evidence. This gate does not claim institutional approval.

## 5. Appendixes

### 5.1 Open Items Before Production Acceptance

| Item | Owner | Required outcome |
|---|---|---|
| Project owner/stakeholder validation, responsible engineering and QA owners | Project owner | Confirm actual owners and applicable validation; no institutional approval is implied. |
| Server hardware, reverse proxy/TLS, network, trusted internal domain | Project owner / hospital IT (unconfirmed) | Fedora Server has 40 GB free; total storage, CPU/RAM, and expansion are unknown. Validate trusted HTTPS and supported-device trust before DEMO completion. |
| Node.js/runtime and library versions; session/cookie design; API contract | Engineering / security | Baseline supported versions and reviewed interface/security contract. |
| Password policy, login failure threshold, password hashing, CAPTCHA accessibility | Security / IT | Approve unresolved values; idle 30-minute and absolute 12-hour sessions, activation 10-minute/five-attempt limit, and temporary-password 24-hour expiry are fixed. |
| Employee dummy data fields, update cadence, active/disabled semantics | IT / HR (unconfirmed) | Provide approved data format and synchronization/refresh process. |
| Internal activation-code and temporary-password delivery channel | IT / admin (unconfirmed) | Establish confidential delivery and operator procedure. |
| Asset catalog, responsible/current using units, physical locations, and migration mapping | IPSRS / asset management (unconfirmed) | Validate equipment records and unit/location ownership. |
| Current regulation, asset-specific interval policy, and policy-review cadence | IPSRS / compliance (unconfirmed) | Verify legal basis and approve schedule configuration. |
| WhatsApp provider, credentials, message template, egress, delivery limits | Project owner / IT (unconfirmed) | Confirm provider and validate working delivery before DEMO completion. |
| File allowlist, local malware scanner, volume capacity, document retention | Project owner / IT / security (unconfirmed) | Validate PDF and JPEG/PNG/WebP scanning/quarantine gates; retain 100 MB per-file ceiling. |
| Separate backup target, encryption-key custody, capacity, alerting, restore runbook | Project owner / hospital IT (unconfirmed) | Confirm separate target and validate daily backups, demo 30-day retention, RPO 24 h, RTO 8 h, and quarterly restore tests. |
| Demo log retention and production business/audit retention | Project owner / hospital stakeholders | Demo logs/backups 30 days; business/audit no automatic deletion. Obtain hospital-approved production policy. |
| User-facing language, accessibility baseline, user validation | Project owner / hospital stakeholders (unconfirmed) | Confirm applicable validation and acceptance criteria before DEMO completion. |
| Synthetic test workload, hardware sizing, browser OS/device minimums | Engineering / QA / IT | Run 1,000 synthetic assets, 10,000 operational records, 1,000 accounts, 100 concurrent users with k6; do not treat as RS sizing. CPU/RAM and representative RS workload remain unknown. |
| Launch date, budget, pilot locations, training, support ownership | Project owner / hospital stakeholders | Approve delivery plan and operational readiness. |

### 5.2 Regulatory Note

The legal references in §1.4 are candidates for review, not a frozen rules engine. The responsible hospital owner shall verify the official text, amendments, effective status, and applicability to each equipment class. The system shall preserve the source and approval trail used for each configured interval.

### 5.3 Changelog

| Date | Version | Changes | Author |
|---|---|---|---|
| 2026-11-17 | 0.1 | Initial SRS from PRD and stakeholder interview; detailed functional, offline, security, deployment, and QoS requirements | Project team |
| 2026-11-18 | 0.2 | Synchronized approved decisions, explicit demo gate and unresolved prerequisites, and authorized CSV export requirement | Project owner/author |
| 2026-11-18 | 0.3 | Synchronized detailed author-approved interview decisions and actual completed design references; institutional validation remains pending | Project owner/author |

### 5.4 Stakeholder Approvals

| Role | Name | Date | Approval |
|---|---|---|---|
| Hospital sponsor | TBD | TBD | Pending |
| IPSRS representative / Head of IPSRS | TBD | TBD | Pending |
| Head-of-stase / clinician representative | TBD | TBD | Pending |
| Hospital IT | TBD | TBD | Pending |
| Engineering lead | TBD | TBD | Pending |
| QA/security/compliance | TBD | TBD | Pending |
