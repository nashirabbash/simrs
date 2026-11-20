# Invariants domain

_Detailed design baseline 1.0 · 18 November 2026 · author-approved, pending hospital validation._

## Sources and usage

[SRS](../../requirements/SRS.md) defines observable behavior; this document defines cross-flow guards. See the [transition table](state-transition-table.md) for actors and effects, the [SQL schema](../database/schema.sql) for physical constraints, and [OpenAPI](../api/openapi.yaml) for payloads. `INV-*` identifiers are stable for implementation and test traceability.

An operation is complete only when its changes, audit, and required notification work commit. Cross-table guards run in backend transactions; the presence of a SQL `CHECK` is not proof of authorization or cross-table safety.

## Identity and authority

| ID | Invariant | Minimum negative evidence |
|---|---|---|
| INV-01 | Each employee has at most one account and one primary role. Role/stase/status come from an approved dataset update; a partial update does not deactivate rows it omits. | A partial dataset does not alter other employees; a second account is rejected. |
| INV-02 | Every read/mutation checks the current account, employee, session, role, and scope. Changes to role/stase/status and resets revoke sessions atomically. History is never rewritten. | An old session fails after an authority change even if its cookie has not expired. |
| INV-03 | Appointment of a stase/IPSRS head and mandates record the management decision, period, holder, scope, and recorder. A mandate is not approval authority. Admins may record their own mandate based on a management decision; the audit shows both. | A mandate for stase A does not enable submission or management of stase B. |
| INV-04 | Loan submission is a shared capability of active employees, not inheritance of all clinician features. The original requester and borrower stase remain fixed; an admin may reassign management to an eligible employee. | An admin who requested a loan still cannot enter technical findings. |
| INV-05 | A request may not be approved by its requester. A requesting stase head requires the appointed IPSRS head for final approval; only the stage where that head is the approver is skipped. | Stase A's head still needs stase B's head when B uses the equipment; an ordinary admin cannot replace the IPSRS head for the exception. |
| INV-06 | An inactive-stase employee may still log in and use basic access, but unit transactions require an active stase or mandate. An inactive account/employee cannot submit a queue. | Deactivating a stase does not delete accounts, rooms, or employee history. |

## Assets, locations, and work

| ID | Invariant | Minimum negative evidence |
|---|---|---|
| INV-07 | Inventory/QR IDs are permanent and never reused; a QR code is not a credential. Name and category are required at initial entry. Location/unit may be incomplete, with an incomplete label and loan prohibition. | An asset without a room remains discoverable but fails final approval. |
| INV-08 | Lifecycle `active/inactive/disposed`, fitness `not_assessed/fit/unfit`, location, responsible unit, and user unit are separate concepts. Moving rooms does not automatically transfer responsibility or user unit. | `completed` on a report does not automatically make an asset `fit`. |
| INV-09 | A room belongs to one floor/building and one stase. The physical hierarchy must be active for new placement; the room's stase may be inactive. Deactivate children before parents, and relocate all assets still occupying a room before deactivating it. | A room in an inactive stase may still be a location, but an inactive stase cannot be selected as a new borrowing unit. |
| INV-10 | Administrative asset disposal (`disposed`) is final and requires a reason/evidence; it is prohibited while the asset has a reservation, an active loan/unresolved loss obligation, or is in transit to an external vendor. Ordinary deactivation is reversible with an audit. | Disposal is rejected while equipment is at a vendor or has not been returned. |
| INV-11 | Only the active technician responsible for the relevant work may set fitness. Supporting technicians cannot update progress/results. Admins cannot override technical findings. | Another technician may read authorized history, but writing the task result is rejected. |
| INV-12 | Each duplicate report points to a primary report for the same incident and asset, with no chains or cycles. Evidence and original reporter remain unchanged; work and resolution follow the primary report. Separating a duplicate restores its independent hold. | Report A cannot be linked to B if B is already a duplicate of A. |
| INV-13 | Reviewing a report is not the same as resolving the problem. A report hold ends only through a reasoned rejection or valid technical disposition; other holds remain. | Marking a report `reviewed` alone does not make equipment loanable. |
| INV-14 | Ordinary completion is performed by the assigned technician with a result. If equipment cannot be repaired, the report awaits genuinely completed administrative follow-up; a decision or plan alone is insufficient. Fitness remains independent. | A proposed disposal without completed follow-up does not close the report. |
| INV-15 | Reopening an incorrectly closed/incomplete item preserves history and requires reassignment. A new incident is a new report referencing the previous one. Report withdrawal is decided by an admin, not by reporter deletion. | A reporter cannot delete a report that has been accepted. |
| INV-16 | Vendors have no accounts. A service request attaches to existing work/schedule. An admin records the IPSRS head's external approval before execution. An admin records administrative movement; the technician is responsible for physical transfer. | Vendor approval does not close an active clinical loan. |
| INV-17 | Approved service or outbound movement holds new loans. Outbound and return are separate events; an incorrectly recorded outbound movement is corrected with a reason and verified location, not a fictitious vendor return. | Cancelling outbound service without recording the actual location is rejected. |

## Scheduling and loans

| ID | Invariant | Minimum negative evidence |
|---|---|---|
| INV-18 | Per-asset intervals follow vendor procedures and verified mandatory requirements. The next due date is calculated from actual performance and cannot exceed verified certificate/requirement limits. Failed calibration does not extend validity. | A failed result does not clear the calibration hold. |
| INV-19 | A schedule obligation change requires a technician proposal and admin verification based on evidence: interval, due date, basis, deactivation, and maintenance-hold policy. The old schedule remains binding while a proposal is pending. | A proposal to move a date later does not clear overdue status before approval. |
| INV-20 | Overdue calibration always blocks final approval/hand-over. Overdue maintenance blocks them if the approved schedule policy requires it. Date boundaries use the configured hospital time zone. | Changing the browser time zone does not extend validity. |
| INV-21 | An asset may have at most one loan in `reserved`, `active`, or `loss_pending`. A request without final approval does not reserve equipment. The request date is not a future calendar reservation. | Of two concurrent final approvals, one succeeds and one conflicts. |
| INV-22 | Final approval and handover recalculate every `G-LOAN` guard against current server state. Every eligibility-changing operation locks the same asset before feature mutation, following the authorization/reference/asset order in technical design. | A concurrent new report prevents approval based on a stale snapshot. |
| INV-23 | Changing the user unit invalidates pending routes/approvals and reservations, then recalculates the stage. A change of officeholder alone does not invalidate a valid decision. Changing the asset/borrower stase/initial request date requires cancellation and a new request; extending an active loan is a separate flow. | Reassigning management does not change the original requester's identity. |
| INV-24 | Reservations do not expire automatically; an admin may cancel a no-show with a reason. Terminal rejection/cancellation cannot be reopened. | A missed pickup date does not silently release equipment. |
| INV-25 | Hand-over records an eligible recipient and destination room; it updates location/user unit, not responsible unit. Return uses the actual receiving location, not the original location by default. | A return to the warehouse is not automatically recorded at the original emergency department. |
| INV-26 | A loan ends when an admin receives the equipment. Every return creates a required inspection, which may initially be unassigned; the next loan is held until a technician's result marks it fit. Damage creates a related report without duplicating the same inspection work. | Equipment remains held after a return without complaints; technician wait time is not borrower lateness. |
| INV-27 | An eligible manager proposes an extension and an admin decides it; the old due date applies until approval. Loss is settled by an attached hospital decision, not by return. Recovery does not reopen the old loan and requires inspection. | `loss_settled` does not make equipment available or create a fictitious return date. |

### G-LOAN — combined guard

Final approval and hand-over must check: current actor and scope; active borrower/related unit; valid approval route; active lifecycle; complete name/category/responsible unit/internal location; active location hierarchy; `fit`; no unresolved primary report or unpassed return/recovery inspection; no lost status or approved/outbound vendor service; no overdue calibration or blocking overdue maintenance; and an empty loan slot (or a reservation belonging to the same request during hand-over). A room may be in an inactive stase if its room/floor/building are active; that stase does not automatically become a transaction unit.

Checks use current conditions, not only the stored `available` label. Responses state hold reasons the actor may know without exposing private report contents.

## Queues, files, and notifications

| ID | Invariant | Minimum negative evidence |
|---|---|---|
| INV-28 | Queue contents/photos are encrypted per account; the browser key exists only in memory. Logout/expiry locks, but does not delete, the queue. A reactivated owner may review and submit after current checks; an admin cannot impersonate the owner. | A password reset does not remove recovery capability; another account cannot open the ciphertext. |
| INV-29 | Photos are optional, but every selected photo must finish uploading and pass inspection before a report is accepted. Staging is not an operational report; it creates no task or success notification. | Text sent but one photo failed: no report is accepted; the queue remains. |
| INV-30 | Submission identity per reporter is preserved throughout history. An identical finalize returns the same report; different content with an already accepted identity conflicts. The acknowledgement ID/hash must be stored locally before the payload is cleared. | A retry months after a timeout following commit does not create a second report. |
| INV-31 | A draft may be edited/deleted before the first send attempt. After an attempt, check server status first; change the manifest only if it was not accepted. A rejected photo may be repaired without silently deleting the queue. | A send with uncertain status is not immediately deleted as a draft. |
| INV-32 | Unscanned files cannot be read/cached. Maximum size is 100,000,000 bytes per file; PDF for manuals/SOPs, JPEG/PNG/WebP for photos. Validate content, not just filenames. No patient data. | Scanner failure results in quarantine/rejection, not publication. |
| INV-33 | Photos are accessible only to the reporter, admin, responsible technician, or recipient of an IPSRS-head grant for that report/employee with an expiry. Cross-stase technical history does not expose all photos. Offline copies are allowed; revocation applies on reconnection and known expiry applies locally. | A technician outside the case cannot download a photo online without authorization. |
| INV-34 | An old SOP is withdrawn only after a clean, effective replacement is available; versions/history are retained. The risk of waiting for a replacement is not grounds to declare the old SOP safe. Non-queue cache is cleared at logout. | Withdrawal without a replacement is rejected; logout does not delete the report queue. |
| INV-35 | Source changes, audit, and notification work commit together; external delivery occurs after commit. Reminders are unique per cycle/recipient/channel/time; completion/changes cancel obsolete reminders. | Retrying a message does not create a new business task. |
| INV-36 | App/WhatsApp reminders run at H-30/15/7/5/3/1/0 and every seven overdue days. After an outage, send only the latest relevant reminder, not the entire backlog. WhatsApp is not guaranteed exactly-once. | If work is complete before the worker recovers, an old reminder is not sent. |
| INV-37 | All business changes use actor/time/reason audit and historical context; the API provides no audit edit/delete. Deactivation does not erase historical data. Demo mode does not automatically delete business/audit data. | Deactivating an employee does not change an old reporter's name to another user's name. |

## Evidence boundaries

The table above is a test contract, not an application test result. [Technical design](../technical-design.md#testing-strategy) defines integration/fault-injection scenarios. Hospital validation, endpoint security, real devices/browsers, capacity, scanner, WhatsApp, and restore remain acceptance gates in [arc42 §11](../architecture.md#11-risks-and-technical-debts).

History: 1.0 — replaces generic examples following detailed-design interview confirmation.