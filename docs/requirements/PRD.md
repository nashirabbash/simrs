# Product Requirements Document (PRD)

> **Document Status:** Draft — awaiting stakeholder validation
> **Requirements Baseline:** Aligned with [SRS version 0.3](SRS.md), last updated 2026-11-18
> **Product Manager:** Not yet determined
> **Contributors:** Representatives from asset management/IPSRS, technicians, and clinicians; two colleagues as initial interview sources

---
This PRD defines product goals and scope. The [SRS](SRS.md) defines mandatory behavior, acceptance thresholds, and verification evidence. Both documents remain drafts for stakeholder validation; unresolved production inputs remain explicitly open.

The architecture interview was approved by the author only; this approval does not constitute institutional validation. The product and requirements documents remain drafts. See [system architecture](../system-design/architecture.md) for technical realization.

## Executive Summary

**Product Name:** Hospital Medical Equipment Management System

**Problem Statement:**  
The hospital needs a single source of data for medical equipment inventory, locations, maintenance, calibration, loans, and issue reports. Clinicians need to find equipment information quickly, while IPSRS/asset management needs to keep status, history, and follow-up traceable.

**Proposed Solution:**  
Build a responsive web application/PWA with role-based access, QR inventory, mobile scanning, an offline report queue, maintenance schedules, equipment documents, loan approvals, and an admin dashboard. The system is intended for one hospital across all departments/units.

**Success Metrics:**
- Inventory data completeness: baseline and target to be set after the initial baseline.
- Calibration/maintenance schedule compliance: baseline and target to be set with IPSRS.
- Report review and resolution time: baseline and target to be set after the pilot.
- Offline report synchronization success: baseline and target to be set after the pilot.
- On-time return of loaned equipment: baseline and target to be set with IPSRS.

**Launch Target:** Not yet determined

---

## Background & Context

### Why Now?
Equipment is distributed across departments, and its quantity may continue to grow. Manual tracking makes it difficult to locate equipment, check calibration status, handle reports, and audit history. This system brings together clinician, technician, and asset management workflows; implementation needs and launch schedule have not yet been determined.

### User Research & Insights
- **Research Methods:** Initial needs interviews with two colleagues; no field observations, surveys, or operational data analysis have been conducted.
- **Key Findings:**
  - The hospital needs centralized inventory covering every department.
  - Clinicians need mobile access, QR codes, location information, SOPs, and report forms.
  - Technicians need history and tools to manage work and technical schedules.
  - Admin/IPSRS needs account and inventory management, approvals, report assignment, and a dashboard.
  - Connectivity may be interrupted; previously cached equipment information and an offline report queue are needed.
- **User Quotes:** No direct quotes have been collected.

### Market Analysis
- **Market Size:** Not relevant to an internal system for one hospital; not researched.
- **Competitive Landscape:** Not researched.
- **Differentiation:** QR-based quick access, hospital-specific authorization, and offline support in one system.

---

## Goals & Success Criteria

### Business Goals
1. Unify medical and supporting medical equipment records across the hospital.
2. Improve traceability of reports, maintenance, calibration, procurement, transfers, and loans/returns.
3. Help IPSRS manage risks from faulty equipment or missed maintenance schedules.

### User Goals
1. Clinicians can scan QR codes and view equipment information, SOPs, and authorized history.
2. Technicians can manage technical work and schedules and update progress.
3. Admins can monitor assets, review and assign reports, manage accounts, and approve loans.
4. Users can create reports during network outages and submit them after connectivity returns.
5. Admins can export authorized inventory, issue-report, loan, and maintenance/calibration data as CSV.

### Success Metrics (Detailed)

| Metric | Baseline | Target | Timeframe | Measurement Method |
|--------|----------|--------|-----------|-------------------|
| Inventory data completeness | Not measured | Not determined | Pilot baseline, then monthly | Assets with all required fields / all active assets |
| On-time calibration | Not measured | Not determined | Monthly | Calibration schedules completed on or before due date / schedules due |
| Report review time | Not measured | Not determined | Weekly/monthly | Median time from report creation to review |
| Report resolution time | Not measured | Not determined | Monthly | Median time from report creation to resolution; segmented by category |
| Offline queue synchronization | Not measured | Not determined | Weekly/monthly | Offline reports synchronized after connectivity returns / queued offline reports |
| On-time loan returns | Not measured | Not determined | Monthly | Loans returned on or before due date / loans due |
| QR resolution success | Not measured | Not determined | Weekly/monthly | QR scans showing equipment details from network/cache / valid scans |

Operational outcome targets will be set after the baseline and pilot are agreed upon. Technical acceptance targets are already defined by the SRS:

| Acceptance metric | Target | Verification |
|---|---|---|
| Capacity | 1,000 registered accounts; 100 concurrent active users | Representative load test on production-equivalent infrastructure |
| Equipment read latency | p95 server/API response ≤ 2 seconds | Load test with 100 active users |
| Online report submission latency | p95 server/API response ≤ 3 seconds | Same load test; record dataset and workload |
| Monthly service availability | ≥ 99.5%, including planned maintenance as downtime | Hospital-network login/API readiness health checks |
| Recovery Point Objective (RPO) | ≤ 24 hours | Consistent database/file backup and restoration evidence |
| Recovery Time Objective (RTO) | ≤ 8 hours | Quarterly restoration test |
| Individual upload size | Up to 100 MB per permitted PDF or report photo | Boundary tests; reject larger files without a completed record |

The agreed initial synthetic demo profile uses 1,000 assets, 10,000 operational records, and 1,000 accounts with k6 scenarios; it is not actual hospital sizing. The physical server has 40 GB free disk; CPU, RAM, and expansion capacity are unknown. Capacity, latency, recovery, and availability targets require measured evidence. See SRS `REQ-PERF-001–002`, `REQ-REL-003`, and `REQ-AVAIL-001`.

### Non-Goals (Out of Scope)
- Additional direct integrations with external applications or vendor systems beyond the agreed WhatsApp notification API.
- Accounts or portals for external vendors; vendors are manually recorded as service providers.
- Direct integration with the employee database; dummy employee data will be seeded into the database for initial verification.
- Offline loan requests.
- Patient approvals or clinical actions; the system manages assets and equipment operations only.
- Assuming a general calibration interval without verifying applicable regulations and hospital policy.
- Spreadsheet import and overlapping future calendar reservations; dummy seeds and admin entry/edit are sufficient for initial inventory.

---

## User Personas & Use Cases

### Primary Persona: Clinician
- **Role:** Doctor, nurse, or healthcare worker in a hospital department.
- **Goals:** Locate equipment, read SOPs, and report damage/errors by phone.
- **Pain Points:** Equipment locations/status and reporting procedures are not always easy to find.
- **Technical Proficiency:** Not yet researched; the user experience must be simple.
- **Context:** Uses a phone in care areas, including locations with intermittent connectivity.

### Secondary Persona: Medical Equipment Technician
- **Role:** Internal/IPSRS technician handling maintenance and repair work.
- **Goals:** View equipment history, handle assignments, update progress, and manage technical schedules.
- **Pain Points:** Maintenance history and schedules may be scattered.
- **Technical Proficiency:** Not yet researched.
- **Context:** Uses responsive web while inspecting equipment and completing work.

### Tertiary Persona: Admin/Head of IPSRS
- **Role:** Asset management admin; the head of IPSRS uses admin permissions for approvals within their authority.
- **Goals:** Manage accounts/inventory, approve loans, assign reports, and monitor all assets and activities.
- **Pain Points:** Needs a cross-department overview and audit trail.
- **Technical Proficiency:** Not yet researched.
- **Context:** Uses the web application on a hospital PC.

### Key Use Cases

#### Use Case 1: Scan QR and Report an Issue
**Actor:** Clinician  
**Preconditions:** User is signed in; QR code has an equipment ID; equipment data is available on the server or in the device cache.
**Flow:**
1. Clinician scans a QR code with a phone.
2. System reads the unique ID and opens the equipment page.
3. System retrieves the latest data from the server; if offline, it shows matching cached data with its update time.
4. Clinician opens the damage/error report form, enters a description, and may attach a photo.
5. If online, the system saves the report; if offline, it saves the report in the local queue.
6. System shows queue status until the server confirms receipt; failed submissions can be retried.
7. Admin reviews, prioritizes, and assigns the report; the assigned technician updates progress and marks work completed with a result note. Admin can reject or reopen it.

**Expected Outcome:** Report is linked to the equipment, reporter, stase/location, and time; every status or assignment change records actor, timestamp, and note.  
**Edge Cases:** Unknown QR code; cache unavailable or stale; changed data; expired session; failed or duplicate synchronization. Cache older than 30 days produces a log event only, without a user warning. The application preserves pending reports until server acknowledgement is persisted locally; browser/OS eviction, cleared site data, or device loss remain external risks.

#### Use Case 2: Borrow and Return Equipment
**Actor:** Clinician, head of IPSRS/admin, department head if equipment is currently in use by the relevant department  
**Preconditions:** Equipment is registered and its availability status is recorded; user has connectivity.
**Flow:**
1. Clinician selects equipment and submits a request with department, purpose, loan date, and due date.
2. System checks availability and records the request.
3. If the asset has a current using unit, that unit's head approves first; otherwise the request routes directly to an admin.
4. Any admin may give final IPSRS approval. Final approval atomically rechecks current state and creates an exclusive reservation through handover or cancellation. Requests alone do not reserve assets; no overlapping/future calendar reservations are supported.
5. Admin rechecks conditions and records handover, due date, and condition, then records return date and condition.
6. Applicant or admin may cancel before handover; admin cancellation requires a reason. Cancellation releases the reservation. Material request changes require cancellation and a new request; approvals restart if current using unit changes.
7. A new/unreviewed issue report blocks new loan approval or handover until reviewed; technical assessment determines whether restrictions remain.

**Expected Outcome:** Request, approval, loan, and return history is traceable.  
**Edge Cases:** Equipment unavailable; additional approval missing; overdue return; duplicate request; connectivity lost before request is saved.

---

## Product Requirements

### Functional Requirements

#### Must Have (P0) - MVP

1. **Accounts, Login, and Access Control**
   - **Description:** Provide registration, login, password recovery, account profile, password changes, and separate access for admins, technicians, and clinicians.
   - **User Story:** As a hospital employee, I want to sign in according to my role so that I only see relevant features and data.
   - **Acceptance Criteria:**
     - [ ] The application administrator provisions the first admin account.
     - [ ] Registration can proceed only if the employee number matches an active employee in the dummy data.
     - [ ] Admin issues an employee-number-linked activation code in the application and delivers it through an internal channel. It expires after 10 minutes, permits at most five validation attempts, and is consumed on successful activation.
     - [ ] Each employee has one account and one primary role derived with stase from employee data. Role/stase/status changes invalidate sessions atomically; partial employee updates never infer inactivity from missing rows. Inactive-stase employees retain basic access, but unit transactions require an eligible active stase or mandate. Online borrowing is available to all active employees for their own active stase or an explicit management mandate; this is common loan capability, not role inheritance. Head-of-stase approval is limited to its current using stase. Ordinary admins make final approval, except requests by a head of stase require the designated Head IPSRS; an own-unit stage is skipped only when that head would self-approve. No active Head IPSRS/acting appointee means wait; ordinary admins cannot bypass.
     - [ ] Admins can search, create, edit contact details, initiate password resets, and deactivate accounts; deactivation preserves history rather than permanently deleting it.
     - [ ] Registration form includes employee number, phone number, username, password, password confirmation, and optional email; internal CAPTCHA protects registration.
     - [ ] Login uses username/password. Admin delivers a temporary reset password through an internal channel; users must change it at their next successful login. Email is not a login, activation, or reset channel.
     - [ ] Sessions use server-side opaque IDs in HttpOnly, Secure, SameSite=Lax cookies with CSRF protection, a 30-minute idle timeout, and a 12-hour absolute lifetime. Temporary reset passwords expire after 24 hours and require a change before other features.
     - [ ] The API checks every read and mutation against role and stase authority; account deactivation and password reset invalidate sessions.

2. **Inventory and Asset History**
   - **Description:** Manage medical and supporting medical assets across the hospital, including identity, location, vendor, status, procurement, transfers, disposal, loans, and history.
   - **User Story:** As an admin, I want to manage a single inventory so that asset status and changes are traceable.
   - **Acceptance Criteria:**
     - [ ] Admins can create/edit asset identity, procurement, vendors, responsible units, physical locations, and administrative lifecycle.
     - [ ] Inventory requires permanent server UUID/QR, name, and medical/supporting category only. Location, responsible unit, and current using unit may be null. Incomplete assets remain visible but cannot be approved/handed over until responsible unit, known actual room, and technical fitness fit exist. Fitness is not_assessed/fit/unfit; only a technician assigned to related work/inspection can assess it. Room moves do not change organizational units. Brand, model, serial, vendor, and procurement date are optional; provided serial is unique.
     - [ ] System preserves attributable lifecycle, location, loan/return, technical work, and schedule history rather than silently overwriting records.
     - [ ] Technicians manage assigned work and schedules, but only a technician assigned to related work/inspection may change asset technical fitness. Clinicians read basic inventory, locations, fitness, SOPs across stase, without unrestricted technical notes, audit, or employee contacts.
     - [ ] Inventory can be filtered by category, location/department, status, and schedule.

3. **QR and Equipment Information Access**
   - **Description:** Generate a unique QR code for each piece of equipment to open its information and role-specific workflows.
   - **User Story:** As a clinician/technician, I want to scan a QR code so that I can quickly find equipment information and history.
   - **Acceptance Criteria:**
     - [ ] System generates a QR code containing a unique ID, not equipment details directly.
     - [ ] QR code opens the matching equipment page; a clinician scan can lead to the report form.
     - [ ] When online, system retrieves the latest details from the server.
     - [ ] When offline, the application shows only cached equipment details with a matching ID; cache update time is visible.
     - [ ] Unknown QR codes or equipment without cached data produce actionable messages.

4. **Offline Cache and Report Queue**
   - **Description:** Provide limited offline access to previously viewed equipment data, opened documents, and report creation.
   - **User Story:** As a clinician, I want to scan and save reports when the network is down so that information and issues are not lost.
   - **Acceptance Criteria:**
     - [ ] Previously accessed equipment and opened documents are cached for limited offline use; equipment lookup requires an exact QR/inventory-ID match and displays the update time.
     - [ ] Cache refresh runs asynchronously. Equipment data older than 30 days generates a log event only, not a user-facing warning, and remains viewable until logout or storage eviction.
     - [ ] Clinicians can prepare reports with optional photos offline; loans and approvals require connectivity.
     - [ ] Queued report fields and photos are encrypted. An unlocked session can continue during connectivity loss; after logout or app restart, online login is required to unlock queued content. Session expiry locks access but preserves the queue. Disabled accounts cannot send queued reports.
     - [ ] The application requests persistent browser storage, handles quota/write failures, and reports local-save success only after a successful write. Browser/OS eviction, cleared site data, or device loss cannot be prevented or guaranteed against.
     - [ ] Logout deletes non-queue inventory and document cache. The application never intentionally evicts or deletes pending reports before server acknowledgement is persisted locally. Queue keys are account-specific and protected server-side; password reset must preserve recoverability.
     - [ ] Retries are idempotent, including timeout after server commit; remove acknowledged entries only after acknowledgement is persisted locally.

5. **Damage and Error Reporting**
   - **Description:** Collect equipment damage/error reports and support review, assignment, and work progress.
   - **User Story:** As a clinician, I want to report an issue from scanned equipment so that IPSRS can follow up.
   - **Acceptance Criteria:**
     - [ ] Form links equipment/QR ID, reporter, employee-derived stase/location, creation time, type (damage, equipment error, or other), and required description; photo is optional and patient-data fields are excluded.
     - [ ] Admin receives an in-app report notification.
     - [ ] Admin reviews and sets priority (low, medium, high, or critical), assigns an internal technician, or records a vendor as external performer; vendors have no accounts and an accountable internal technician records progress/results from vendor evidence.
     - [ ] Technician assignment triggers WhatsApp through the configured API when available. The in-app task remains authoritative; no delivery success is assumed. Admin sees delivery outcomes and can retry failures without duplicate tasks.
     - [ ] Assigned technicians update progress, estimate completion, and mark work completed with a result note; admin reviews, assigns, rejects, and reopens reports rather than inheriting technician functions.
     - [ ] Report states include new, reviewed, assigned, under_repair, awaiting_followup, completed, rejected, and duplicate. Review does not clear an unresolved report hold; unresolved accepted incidents block loans until technical disposition. Duplicate reports link to a primary incident, keep reporter/evidence, share work, and may be detached by admin with reason. Unrepairable work remains awaiting_followup until actual administrative follow-up completes.
     - [ ] Assigned technician completion records result; technical fitness is separate and editable only by assigned technician. Reopen only erroneous/incomplete closure to reviewed, preserving assignment history. A new incident is a new report linked to prior history.
     - [ ] Every status or assignment change records actor, timestamp, and note; unauthorized technicians cannot update unassigned work.

6. **Maintenance, Calibration, and Reminders**
   - **Description:** Technicians manage technical work/schedules; admins approve changes that require approval.
   - **User Story:** As a technician, I want to manage schedules and maintenance history so that equipment is serviced according to applicable needs and rules.
   - **Acceptance Criteria:**
     - [ ] All technicians can create/update technical schedules and record maintenance/calibration results. Technician-proposed interval changes require admin approval. Preserve source/policy, reason, previous/new values, effective date, approver, timestamp, and change history.
     - [ ] System supports fit-for-use/not-fit-for-use status and relevant evidence or notes.
     - [ ] Reminders are scheduled for 30, 15, 7, 5, 3, and 1 days before the due date, and on the due date.
     - [ ] In-app and WhatsApp reminders go to responsible recipients at H-30,-15,-7,-5,-3,-1,0, then every seven days overdue. Outage catch-up coalesces to latest relevant reminder; completion/change cancels obsolete reminders.
     - [ ] IPSRS sets intervals per asset from verified applicable Ministry of Health rules and written hospital policy. Do not hard-code universal intervals or imply automatic regulatory certification.

7. **Loans, Approvals, and Returns**
   - **Description:** Record requests and the full equipment loan lifecycle with appropriate approvals.
   - **User Story:** As a clinician, I want to request equipment so that availability and usage authorization are recorded.
   - **Acceptance Criteria:**
     - [ ] Clinicians can request equipment, department, purpose, loan date, and due date while online.
     - [ ] If equipment has a current using unit, its head approves first; otherwise the request routes directly to an admin. Any admin may make final approval.
     - [ ] Requests do not reserve equipment. Final approval atomically rechecks state and creates an exclusive reservation until handover or cancellation; no overlapping/future calendar reservations are supported.
     - [ ] Admin records handover and return with condition, borrower, dates, due date, and recording admin. Active loan begins at handover.
     - [ ] Applicant or admin may cancel before handover; admin cancellation records reason and audit, and releases reservation. Rejected/cancelled requests cannot be resurrected. Material changes require a new request; changes to current using unit invalidate approvals and restart routing.
     - [ ] A new/unreviewed issue report blocks new loan approval or handover until review; technical assessment determines whether restrictions remain. Existing loans are not automatically returned.
     - [ ] Return records actual received room/condition, closes loan immediately, and creates pending-assignment inspection; technician assignment is optional. No overdue count accrues while awaiting assignment, but every return blocks new loans until assigned technician inspection marks fit. Loss closure requires attached formal RS decision and becomes loss_settled, not returned.

8. **Manuals and SOPs**
   - **Description:** Upload PDF manuals and SOPs, then display them in a book-style reader.
   - **User Story:** As a clinician/technician, I want to read equipment guidance in the system so that I do not need to search for separate documents.
   - **Acceptance Criteria:**
     - [ ] Authorized admins/technicians can upload and link PDF manuals/SOPs to equipment; each file is at most 100 MB. Preserve previous versions and their effective dates.
     - [ ] Reader supports right/left page swipes and zoom on phones and PCs.
     - [ ] Feature and document-completeness status are available; files may be unavailable for some equipment.
     - [ ] Newly opened documents can be cached offline automatically.
     - [ ] SOP withdrawal is allowed only after a clean effective replacement exists; retain authorized version history. This deliberately leaves a harmful old SOP active until replacement is ready, an accepted safety risk requiring institutional review.

9. **Activity History**
   - **Description:** Provide history according to each role's access.
   - **User Story:** As a user, I want to see relevant activity so that I understand equipment status and context.
   - **Acceptance Criteria:**
     - [ ] Admins can view reports for all equipment and history across the hospital.
     - [ ] Technicians can read technical history across stase; report progress changes remain limited to the assigned technician.
     - [ ] Clinicians can view scanned equipment, location, authorized actions/history, and their own reports.
     - [ ] History supports filtering by equipment, location/department, status, event type, and date range.

10. **Audit Trail**
   - **Description:** Preserve attributable changes across accounts, assets, reports, assignments, schedules, interval approvals, loans, and document versions.
   - **User Story:** As an authorized reviewer, I want to inspect change history so that operational decisions remain accountable.
   - **Acceptance Criteria:**
     - [ ] Each event records actor, timestamp, entity, action, and before/after values or an equivalent change description.
     - [ ] Ordinary users cannot edit or delete audit events; account deactivation preserves attribution.
     - [ ] Demo business/audit records have no automatic deletion; dataset reset requires an explicit operator action outside ordinary user UI. Production retention classes, durations, legal holds, deletion authority, and audit viewers require institutional approval.

11. **Admin Dashboard and Account Management**
   - **Description:** Show asset and work status and provide account administration.
   - **User Story:** As an admin, I want to monitor assets and follow-up in one place so that I can set priorities.
   - **Acceptance Criteria:**
     - [ ] Dashboard shows asset counts by medical/supporting category, faulty assets, and equipment under repair.
     - [ ] Dashboard shows maintenance/calibration due, active and overdue loans, and pending approvals; each metric's definition and date basis are documented.
     - [ ] Metrics can be filtered by location/department and date range.
     - [ ] Admins can search, add, edit, verify, and deactivate accounts.
     - [ ] Account deactivation preserves history attribution and audit records.

12. **Admin CSV Exports**
   - **Description:** Export authorized operational inventories and reports for administrative use.
   - **User Story:** As an admin, I want CSV exports of inventory, issue reports, loans, and maintenance/calibration records so that I can review and process operational data.
   - **Acceptance Criteria:**
     - [ ] Admins can export inventories, issue reports, loans, and maintenance/calibration lists and results using current authorized filters.
     - [ ] Exports exclude employee and other data the requesting admin is not authorized to access; spreadsheet formula injection is prevented.
     - [ ] API authorization denies non-admin export requests.
     - [ ] See SRS `REQ-FUNC-021` for mandatory behavior and verification.

Demo completion and production rollout require all operational prerequisites and verification evidence, including trusted HTTPS, separate backup media, real WhatsApp access, malware scanning, capacity/security/restore tests, and relevant IPSRS/IT/user validation. Their availability is not yet confirmed. The author owns project decisions and prerequisite follow-up; institutional validation remains with the appropriate hospital roles.

#### Should Have (P1) - Post-Launch
1. Official employee database integration after the hospital provides access and approves data governance.
2. External vendor portal/accounts to receive assignments and submit updates.
3. Enhanced multi-channel notifications and analytics reports after channels and operational owners are decided.

#### Nice to Have (P2) - Future Consideration
1. Predictive analysis for maintenance needs or failure risk; sufficient historical data is required.
2. Additional integrations with other hospital systems after requirements and integration owners are agreed upon.

### Non-Functional Requirements

#### Performance
- Support 1,000 registered accounts and 100 concurrent active users.
- Under representative load with 100 active users, p95 server/API response is ≤ 2 seconds for equipment reads and ≤ 3 seconds for online report submission; record workload, dataset, and production-equivalent configuration.
- QR scans show cached data without connectivity when equipment cache exists; cache updates run asynchronously.

#### Security & Privacy
- Server-side authorization for every role and action; local access must not expand server permissions.
- Store passwords with a current secure hashing scheme. Protect transport over HTTPS, keep integration secrets server-side, and invalidate sessions after deactivation or reset. Session/reset timing is fixed above for the demo; password and abuse-control policies still require detailed security decisions and hospital approval before operational use.
- Registration CAPTCHA is self-hosted; login uses rate limiting and additional CAPTCHA after repeated failed attempts.
- Admin-issued activation codes are employee-number-linked, single-use, expire after 10 minutes, and permit at most five validation attempts; internal delivery channel remains an operational decision.
- Encrypt offline reports and photos; an unlocked session remains usable during connectivity loss. After logout or app restart, online login is required to unlock the queue. Browser/OS eviction, cleared site data, and device loss cannot be guaranteed against; request persistent storage and report save success only after a successful write.
- Deactivated accounts preserve audit attribution. Validate untrusted inputs, IDs, state transitions, and uploads on the server; test cross-role and cross-stase denial.
- Allow PDF manuals/SOPs and JPEG/PNG/WebP report photos, at most 100 MB per file. Detect actual content instead of trusting extension/browser MIME, use generated server paths, and authorize access. Quarantine uploads until local malware scanning succeeds; scanner failure/down means content is not published.
- Back up a consistent database/file recovery point daily at 00:00, encrypted, to separate media. Test restoration quarterly for RPO ≤ 24 hours and RTO ≤ 8 hours.
- Exclude patient data from system entities, cache, reports, logs, and analytics; never log passwords, activation codes, or integration secrets.

#### Reliability, Availability, and Observability
- Preserve queued reports until durable server acknowledgement; retries must not duplicate server reports or technician tasks. Browser/OS eviction and device loss remain outside the durability guarantee.
- Verify interruption, restart, logout/login, session expiry, server rejection, and timeout-after-commit recovery.
- Target ≥ 99.5% availability per calendar month, including planned maintenance as downtime; measure login/API readiness from the hospital network. No achieved availability is claimed before calendar-month evidence.
- Log authentication, cache staleness, report synchronization, status changes, notifications, reminders, loans, and backup outcomes with timestamp, event type, outcome, and correlation ID where applicable.
- Equipment cache older than 30 days creates logs only, not a user warning. Demo operational logs and daily encrypted backups are retained 30 days. Production retention, legal holds, key custody, alert recipients, and monitoring ownership require hospital approval.

#### Scalability
- Initial target: 1,000 accounts and 100 concurrent active users at one hospital.
- Inventory data is designed to grow without changing QR and history workflows.
- Each hospital uses a separate installation with deployment configuration; multi-tenancy is out of scope.

#### Accessibility
- Confirm user-facing language, accessibility baseline, accommodations, and training requirements with hospital stakeholders before acceptance testing; WCAG 2.1 AA remains a proposed design baseline, not a settled SRS acceptance threshold.
- Design keyboard-operable controls, screen-reader-friendly labels, sufficient contrast, and clear validation/offline status.

#### Browser/Platform Support
- Support the two latest stable versions of Chrome and Safari across supported desktop/mobile operating systems.
- Test Chrome on desktop/Android and Safari on supported Apple devices, including QR and offline behavior; record minimum OS/device versions before pilot.
- Application must request camera permission with an explanation and provide an alternative QR ID input if the camera is unavailable.

## User Experience & Design

### User Flow Diagram
Use the [SRS system-context diagram](SRS.md#21-product-perspective) as the baseline. Key interaction flows are specified above and in SRS `REQ-FUNC-001–021`; detailed UX diagrams remain a design deliverable.

### Wireframes/Mockups
Not yet available. Minimum screens: login/register/forgot password, role-specific home, QR scanner, equipment details, report form, offline queue, inventory, maintenance schedule/history, PDF reader, loan/approval, dashboard, and account management.

### Key Interactions
1. **Scan QR**
   - **Trigger:** User opens the QR scanner.
   - **Behavior:** System opens equipment by ID; uses the server when online or matching cache when offline.
   - **Feedback:** Show location, connection status, and cache update time.
2. **Save report offline**
   - **Trigger:** User submits a report without connectivity.
   - **Behavior:** Save it to the local queue and submit it when connectivity returns.
   - **Feedback:** Show pending, failed, or server-confirmed status; provide a retry option.
3. **Loan approval**
   - **Trigger:** Loan request is submitted.
   - **Behavior:** If the asset has a current using unit, route to that unit's head first, then an admin; otherwise route directly to an admin. Any admin may make final approval. Final approval creates an exclusive reservation after rechecking current state.
   - **Feedback:** User sees approval status and decision.

### Design Principles for This Product
- Reduce manual input: populate equipment, reporter, department/location, and time from system context when available.
- Prioritize intuitive, familiar mobile and desktop workflows; establish the visual reference, user-facing language, and usability thresholds through research and task testing.
- Display cached update time; record equipment cache older than 30 days in logs only, without a user-facing stale-data warning.
- Preserve pending reports against application deletion/eviction until acknowledgement is persisted locally; explain external browser/device-loss risks.
- Clearly separate each role's functions.

---

## Technical Specifications

### System Architecture

The application runs on the author's physical Fedora Server using rootless Podman and systemd/Quadlet. It has three application containers: TanStack Start UI, Elysia as the sole API/backend, and PostgreSQL. Host services provide the reverse proxy, malware scanner, and backup scheduler. One trusted internal HTTPS origin routes UI and API traffic; the PWA provides limited offline cache and encrypted reporting queue. See [system architecture](../system-design/architecture.md) for realization details.
The server has 40 GB free disk; CPU, RAM, and expansion are unknown. HTTPS trust/domain, separate backup media, WhatsApp access, local scanner, and institutional validators remain unconfirmed. Each hospital uses separate infrastructure configuration; authorized admins manage operational settings. All application data access goes through Elysia; the UI has no database connection.

### Data Model
Conceptual entities:
- **Account/Employee:** employee number, active status, one account/primary role per employee, stase, optional email, phone, username, password hash, and activation code issuance/expiry/attempt/consumption state.
- **Role/Authority:** admin, technician, clinician; using-unit head approval is scoped to the current using unit; every admin may make final loan approval. Admin has no technician/clinician inheritance.
- **Equipment:** inventory/QR ID, identity, category, responsible unit, current using unit, physical location/room, vendor, lifecycle, technical fitness, usage state, procurement data, and schedules.
- **Asset Event:** procurement, location/status change, loan/return, maintenance, calibration, report, and disposal.
- **Report:** equipment, reporter, type, priority, required description, optional photo, structured status, notes, assignment, estimated completion, and timestamps.
- **Technical Schedule/Work:** equipment, activity type, interval/due date, assignee, result/evidence, source/policy, reason, effective date, and approved interval-change history.
- **Loan:** equipment, borrower, requesting unit, purpose, requested dates, sequential scoped approvals, reservation, actual handover/return dates, conditions, and recording admin.
- **Vendor and Documents:** manually entered vendor references; equipment-linked PDF manual/SOP versions, effective dates, completeness status, and cache metadata.
- **Offline Queue:** local ID, encrypted report, creation time, submission status, retry count, and server ID after confirmation.

Required/optional inventory fields and role ownership are fixed above and in SRS `REQ-FUNC-006`. Physical schema, further attributes, and retention policy remain technical/operational design inputs.

### API Requirements

#### Endpoints Needed
API contracts will be set during technical design. All data access goes through Elysia; TanStack Start consumes the API through one internal HTTPS origin.

| Endpoint | Method | Purpose | Request | Response |
|----------|--------|---------|---------|----------|
| `/api/auth/*` | Per contract | Login, registration, password reset | Schema to be determined | Schema to be determined |
| `/api/assets/*` | Per contract | Inventory, QR, locations, and cache | Schema to be determined | Schema to be determined |
| `/api/reports/*` | Per contract | Reports, status, and offline synchronization | Schema to be determined | Schema to be determined |
| `/api/maintenance/*` | Per contract | Schedules, work, and reminders | Schema to be determined | Schema to be determined |
| `/api/loans/*` | Per contract | Requests, approvals, and returns | Schema to be determined | Schema to be determined |

### Third-Party Integrations

- **WhatsApp API:** Provider/credentials and outbound connectivity are unconfirmed. When configured, backend sends technician task summaries; delivery is not assumed and the task remains authoritative.
- **CAPTCHA:** Self-hosted; no external CAPTCHA service required. Thresholds/accessibility remain open.
- **File storage:** Local server volume; uploads remain quarantined until local malware scan succeeds.
- **Email:** Not required; account email is optional and not used for login/verification/password reset.
- **Deployment:** Rootless Podman with systemd/Quadlet on Fedora Server; host reverse proxy, scanner, and backup scheduler are outside the three application containers.

### Technical Constraints
- Offline support is required for scanning cached data, opening cached documents, and queuing reports; loans require connectivity. Browser storage persistence is requested, but platform eviction/device loss cannot be prevented.
- UI and API use separate containers (TanStack Start and Elysia); PostgreSQL is the third application container on the author's physical Fedora Server using rootless Podman and systemd/Quadlet.
- Each hospital uses a separate installation and per-deployment infrastructure configuration; admins manage operational configuration.
- One trusted internal HTTPS origin is required for PWA and camera access; domain, trust chain, and host reverse proxy remain unconfirmed.
- WhatsApp provider/credentials/connectivity are unconfirmed; no simulated delivery success. Secrets remain server-side.
- Calibration intervals follow applicable Ministry of Health requirements and hospital policy; do not assume universal intervals without validation.
- Uploads are limited to 100 MB per file; enforce content detection, authorized access, quarantine pending local scan success, and reject invalid/oversized content without success.
- Releases identify UI/API versions, build provenance, migration requirements, backup prerequisites, and rollback/forward-recovery procedures; do not expose secrets in images.
- Deliver installation, configuration, rollback, backup/restore, account administration, and incident troubleshooting instructions; verify with an operator who did not build the system.
- Version, review, and document production releases and data migrations; make changes reversible where technically feasible.
- The “type C hospital” equipment list must be validated against current requirements and service capabilities; repealed rules are not active grounds.

### Analytics & Tracking

#### Events to Track
| Event Name | Trigger | Properties | Purpose |
|------------|---------|------------|---------|
| `asset_qr_scanned` | QR scanned | asset_id, role, online/offline, cache_age | Measure access success |
| `offline_report_queued` | Report saved offline | report_type, asset_id, queued_at | Measure offline needs |
| `offline_report_synced` | Server confirms queued report | report_id, queue_duration, retries | Measure synchronization |
| `report_status_changed` | Report status changes | report_id, old_status, new_status, actor_role | Measure follow-up time |
| `maintenance_due/completed` | Schedule becomes due/completed | asset_id, activity_type, due_at, completed_at | Measure schedule compliance |
| `loan_decided/returned` | Loan is decided/returned | asset_id, department, due_at, returned_at | Measure loan workflow |
| `technician_task_whatsapp_sent` | Admin assigns technician | task_id, technician_id, delivery_status | Measure notification delivery |

Analytics must not collect patient data; events record only minimum asset operational data.

### SRS Traceability

| PRD scope | SRS requirements |
|---|---|
| Accounts and access | `REQ-FUNC-001–005`, `REQ-SEC-001–005` |
| Inventory, QR, cache, and offline reports | `REQ-FUNC-006–009`, `REQ-REL-001–002` |
| Reporting, assignments, and notifications | `REQ-FUNC-010–012` |
| Maintenance, calibration, and reminders | `REQ-FUNC-013–014`, `REQ-COMP-001` |
| Loans, approvals, handover, and return | `REQ-FUNC-015–016` |
| Documents, history, dashboard, audit, and exports | `REQ-FUNC-017–021`, `REQ-COMP-002` |
| Capacity, latency, and uploads | `REQ-PERF-001–002` |
| Recovery, availability, and logs | `REQ-REL-003`, `REQ-AVAIL-001`, `REQ-OBS-001` |
| Installation, configuration, and isolation | `REQ-INST-001–002`, `REQ-DIST-001` |
| Releases, runbooks, and change management | `REQ-BUILD-001`, `REQ-MAINT-001`, `REQ-CM-001` |
| Browser support | `REQ-PORT-001` |
Demo completion requires evidence for every applicable verification gate and confirmed operational prerequisites; current blockers include trusted HTTPS, separate backup target, real WhatsApp/API, malware scanner, server CPU/RAM/resources, load/security/restore evidence, and relevant IPSRS/IT/user validators. None is claimed complete.

Acceptance follows [SRS verification requirements](SRS.md#4-verification), including negative access cases, offline recovery, upload boundaries, supported browsers, load, security, and restore evidence. UI completion alone is not acceptance.

---

## Go-to-Market Strategy

### Launch Plan
- **Beta/Alpha Testing:** Internal pilot with admin/IPSRS, technicians, and clinician representatives; hospital selects location and participants.
- **Phased Rollout:** Start with one or more pilot departments, then expand hospital-wide after offline, QR, and access workflows are validated.
- **Launch Date:** Not yet determined.
- **Launch Channels:** Internal communication and user training; hospital determines channels and schedule.

### Marketing & Positioning
- **Value Proposition:** Find equipment, report issues, and track maintenance through one QR-connected system.
- **Key Messages:**
  - Clinicians: scan equipment and report issues by phone, including during network outages.
  - Technicians/IPSRS: manage schedules, progress, and equipment history.
  - Asset management: monitor inventory, risks, loans, and approvals.
- **Marketing Channels:** Internal communication and training; no external marketing for the MVP.

### Sales Enablement (if B2B)
Not applicable to an internal product for one hospital.

### Support & Documentation
- **User Documentation:** Quick guides for accounts, QR scanning, offline reports, inventory, maintenance, and loans.
- **Support Team Training:** Admin/IPSRS is the initial support point; final owner is not yet determined.
- **FAQ:** Offline cache behavior, synchronization status, unknown QR codes, and loan approvals.

---

## Dependencies & Risks

### Dependencies
| Dependency | Owner | Status | Impact if Delayed | Mitigation |
|------------|-------|--------|-------------------|------------|
| Dummy employee data | Hospital/IT | Needs preparation | Activation and role assignment cannot be validated | Provide an approved active dataset; verify employee numbers and internal activation codes |
| Asset, location/department, vendor, and category lists | IPSRS/asset management | Not confirmed | QR, inventory, and dashboard data may be inaccurate | Validate format and completeness before migration |
| Applicable calibration/maintenance rules | IPSRS/compliance | Requires verification | Reminders may use incorrect intervals | Verify current rules and written per-equipment policy before configuration |
| Server infrastructure, HTTPS domain, and network | Author / Hospital IT | Fedora Server and 40 GB free disk confirmed; CPU/RAM, trusted HTTPS, and expansion unknown | Deployment or internal access may fail | Verify rootless Podman/Quadlet, trusted internal HTTPS, and measured resources |
| Manuals, SOPs, and PDF documents | IPSRS/departments | Not confirmed | Document reader may lack complete content | Show completeness status and prepare priority documents |
| WhatsApp API and outbound connectivity | Author / IT/IPSRS | Provider, credentials, and egress unconfirmed | Technicians may not receive assignment notifications | Validate real provider, credentials, template, and connectivity; no simulated success |
| NAS/backup media | Author / Hospital IT | Separate target unconfirmed | Recovery targets may fail | Provide separate media and verify daily backup and quarterly restore |

### Risks & Mitigation

#### High Risk
1. **Offline cache shows equipment information that has changed.**
   - **Probability:** Medium
   - **Impact:** High
   - **Mitigation:** Show cached update time, refresh asynchronously, log equipment cache older than 30 days without user warnings, and keep loans/approvals online-only.
   - **Owner:** Engineering and IPSRS.
2. **Incorrect calibration intervals due to changes in rules or policy.**
   - **Probability:** Medium
   - **Impact:** High
   - **Mitigation:** Verify current requirements and hospital policy; do not hard-code universal intervals; record source, reason, and approval for changes.
   - **Owner:** IPSRS/compliance.
3. **Offline reports are lost or submitted more than once.**
   - **Probability:** Medium
   - **Impact:** High
   - **Mitigation:** Keep reports queued until server acknowledgement; support idempotent retries; show failed status and the user's queue.
   - **Owner:** Engineering.
4. **Registration with an invalid or leaked employee number/activation code.**
   - **Probability:** Medium
   - **Impact:** High
   - **Mitigation:** Admin-issued employee-linked codes, one use, 10-minute expiry, at most five attempts, and confidential internal delivery.
   - **Owner:** IT/administrator.

#### Medium Risk
1. Dummy employee numbers may not match account or role data. Validate format/uniqueness and admin workflows before launch.
2. Head of IPSRS/department-head authority may not match the organizational structure. Hospital approves the access and delegation matrix before acceptance testing.
3. Large PDFs may fill device cache. Apply document cache expiry after 30 days and application cache eviction without intentionally deleting pending reports. Browser/OS eviction, cleared site data, or device loss remain separate residual risks.
4. Legacy inventory may use a class C taxonomy that no longer matches regulations. Validate the catalog against service capabilities and current rules; avoid claiming automatic compliance.

### Open Questions
- [ ] Runtime versions, password policy, login thresholds, CAPTCHA accessibility, and queue key lifecycle. Session cookie design and demo timeouts are fixed above; production validation remains required.
- [ ] Browser quota/write-failure handling, key backup/rotation, and disabled-account queue recovery; external platform eviction remains outside the application guarantee.
- [ ] Confidential delivery procedure for activation codes/temporary passwords, and dummy employee data refresh including inactive employees or unit transfers.
- [ ] Production backup/log/audit/business retention, legal holds, key custody, alerts, and restore runbook; demo logs and backups retain 30 days.
- [ ] WhatsApp provider/credentials/template/egress, local malware scanner, file capacity, and trusted HTTPS certificate/domain.
- [ ] Actual hospital inventory volume, workload, CPU/RAM, browser OS/device minimums, language, accessibility, usability baseline, and outcome targets. The synthetic k6 profile is fixed for initial demo testing, not hospital sizing.
- [ ] All demo-completion prerequisites: separate backup media, HTTPS devices, real WhatsApp, scanner, load/security/restore/availability evidence, and relevant IPSRS/IT/user validation.
- [ ] Budget, release date, product owner, and stakeholder approval.

---

## Timeline & Milestones

### Development Phases

| Phase | Timeline | Key Deliverables | Owner |
|-------|----------|------------------|-------|
| **Discovery** | Not yet determined | Validate workflows, asset data, access matrix, and regulations | Product/IPSRS |
| **Design** | Not yet determined | Mobile/PC wireframes, offline, QR, reporting, and approval flows | Design/Product |
| **Development Sprint 1** | Not yet determined | Accounts, roles, inventory, locations, QR, and history | Engineering |
| **Development Sprint 2** | Not yet determined | Offline reports, maintenance, documents, loans, dashboard | Engineering |
| **QA & Testing** | Not yet determined | Role denial, offline recovery/idempotency, QR/PDF/browser coverage, 100-user p95 load, 100 MB boundaries, availability monitoring, security, and restore evidence; all demo prerequisites and validations must pass | QA/Engineering |
| **Beta Launch** | Not yet determined | Department pilot and baseline collection | Product/IPSRS |
| **Full Launch** | Not yet determined | Hospital-wide rollout after pilot approval | Hospital |
| **Post-Launch** | Not yet determined | Metrics monitoring and improvements | Product/Engineering |

### Key Milestones
- **Data and regulatory validation:** Date not yet determined — IPSRS/compliance approval.
- **Core workflow pilot:** Date not yet determined — scanning, offline reports, loans, and maintenance.
- **Rollout decision:** Date not yet determined — based on pilot results and hospital approval.

---

## Resources & Team

### Core Team
- **Product Manager:** Not yet determined
- **Engineering Lead:** Not yet determined
- **Design Lead:** Not yet determined
- **QA Lead:** Not yet determined
- **Marketing Lead:** Not applicable to the internal MVP; hospital handles internal communication

### Budget (if applicable)
- **Development:** Not yet determined
- **Design:** Not yet determined
- **Marketing:** Not yet determined; no external marketing for the MVP
- **Third-party Services:** Not yet determined
- **Total:** Not yet determined

---

## Post-Launch Plan

### Success Criteria Check-in Schedule
- **Week 1:** Review scan errors, verified accounts, offline queue/synchronization, new reports, and pilot feedback.
- **Week 4:** Review inventory baseline metrics, schedule compliance, follow-up time, loans, and capacity.
- **Week 12:** Review operational trends, targets after baseline, full rollout readiness, and future priorities.

### Iteration Plan
- **Feedback Collection:** Collect feedback from admins, technicians, and clinicians during the pilot; hospital determines method and owner.
- **Update Cadence:** Not yet determined; changes follow risk priorities and pilot results.
- **Sunset Plan:** Not applicable to the MVP.

### Learning Goals
- Measure scanning and cache reliability when connectivity is unavailable.
- Determine whether reporting, approval, and maintenance workflows match actual IPSRS/department work.
- Set metric baselines and targets based on actual usage.

---

## Appendix

### References
- **Ministry of Health Regulation No. 15 of 2023 on Medical Equipment Maintenance in Healthcare Facilities** — candidate maintenance source; hospital compliance/IPSRS must verify current status and applicability before configuration. [JDIH BPK](https://peraturan.bpk.go.id/Details/249191/permenkes-no-15-tahun-2023)
- **Ministry of Health Regulation No. 5 of 2026 on Healthcare Supplies** — candidate regulatory source; verify official text, transitional provisions, current status, and device applicability. [JDIH Kemenkes](https://jdih.kemkes.go.id/documents/peraturan-menteri-kesehatan-nomor-5-tahun-2026)
- **Director General of Health Services Decree No. HK.02.02/D/43649/2024 on Test and/or Calibration Work Methods for Medical Equipment** — candidate testing/calibration source; verify applicability alongside current regulations. [JDIH Kemenkes](https://jdih.kemkes.go.id/documents/keputusan-direktur-jenderal-pelayanan-kesehatan-nomor-hk0202d436492024)
- **Ministry of Health Regulation No. 6 of 2026 on Hospitals** — candidate hospital-requirements source; validate the equipment catalog against current legal requirements and actual services rather than assuming an old class C list applies. [JDIH Kemenkes](https://jdih.kemkes.go.id/documents/peraturan-menteri-kesehatan-nomor-6-tahun-2026)
- These references do not establish automatic legal compliance. Hospital compliance/IPSRS verifies official text, amendments, effective status, device applicability, and written policy before configuration and periodic review.
- **Software Requirements Specification, version 0.2 (2026-11-18):** [SRS.md](SRS.md) — mandatory behavior, acceptance targets, verification, and unresolved operational inputs.
- Initial needs interviews with two colleagues; project conversation notes.
- [System architecture](../system-design/architecture.md) — author-approved arc42 design; detailed contracts and test evidence are not yet completed.
- **TanStack Start — Server Functions:** https://tanstack.com/start/latest/docs/framework/react/guide/server-functions — the application uses Elysia as its sole API/backend, according to the architecture decision.
- **TanStack Start — Server Routes:** https://tanstack.com/start/latest/docs/framework/react/guide/server-routes
- **MDN — Secure Contexts:** https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts — HTTPS is required for camera and service worker access on devices other than localhost.

### Changelog
| Date | Version | Changes | Author |
|------|---------|---------|--------|
| Not yet determined | 0.1 | Initial draft based on interviews and regulatory research | Not yet determined |
| Not yet determined | 0.2 | Technical, deployment, secure activation, WhatsApp, and backup specifications updated after interviews | Not yet determined |
| SRS baseline: 2026-11-17 | 0.3 | Aligned with SRS v0.1: activation limits, role ownership, workflows, offline/cache rules, uploads, QoS, audit, and traceability | Project team |
| 2026-11-18 | 0.5 | Synchronized detailed author-approved interview decisions and linked completed contract paths; institutional validation remains pending | Project author |

### Stakeholder Approvals
- [ ] Engineering Lead - Not yet determined - Not yet determined
- [ ] Design Lead - Not yet determined - Not yet determined
- [ ] IPSRS Representative - Not yet determined - Not yet determined
- [ ] Department Head/Clinician - Not yet determined - Not yet determined
- [ ] Executive Sponsor - Not yet determined - Not yet determined
