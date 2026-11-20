# Domain state transition table

_Detailed design baseline 1.0 · 18 November 2026 · author decisions, not yet implementation evidence._

## Conventions

States use the same tokens as [OpenAPI](../api/openapi.yaml) and [SQL](../database/schema.sql). Actor means an active account with scope at the time of the action. Every row requires the appropriate version, audit, and transaction; state/version violations return `409`, scope denial `403`, and invalid input `422`. [Invariants](invariants.md) apply even when not repeated in each row.

`G-LOAN` is the combined guard in invariants. “Admin” does not grant authority to make technical findings; “technician” for task results always means the currently assigned responsible technician. `—` means creation or no state change.

## Assets and locations

| From → to | Trigger / actor | Guard | Effect |
|---|---|---|---|
| — → active | Admin creates asset | Valid name/category; new ID | Permanent QR; fitness `not_assessed`; location/unit may be empty, marked incomplete |
| active → inactive | Admin deactivates | Reason; no falsified return/service | Unavailable for new loans; history retained |
| inactive → active | Admin activates | Reason; valid current reference | Does not automatically change fitness or clear holds |
| active/inactive → disposed | Admin records disposal | Evidence/reason; no reservation/active loan/outbound service | Final; identity/history retained |
| not_assessed/fit/unfit → fit/unfit | Technician records result | Related active task; finding/evidence | New finding; recalculate holds; old result is not silently overwritten |
| Location → location | Admin records movement | Active room/floor/building or official service flow | Snapshot old/new location; responsibility unchanged |
| Lost location → room | Admin records recovery | Verified location; related loss history | Create required inspection; do not reopen a `loss_settled` loan |
| Active room → inactive | Admin | No assets still occupying it | Room name/stase history retained |
| Active floor/building → inactive | Admin | All children inactive | Cannot be a new placement destination |
| Active stase → inactive | Admin | Reason/audit | Employee/room relationships retained; new unit transactions restricted |

## Reports and work

Native editable source: [report-state.drawio](report-state.drawio), pages **Handling and closure** ([PNG](../diagrams/report-state-1.png)) and **Duplicate linkage** ([PNG](../diagrams/report-state-2.png)).

```mermaid
stateDiagram-v2
    accTitle: Equipment issue report lifecycle
    accDescr: Ordinary work closes through the assigned technician; unrepairable cases await completed administrative follow-up, while duplicates inherit primary resolution.
    [*] --> new
    new --> reviewed: Admin reviews
    new --> rejected: Admin rejects
    reviewed --> assigned: Admin assigns
    reviewed --> rejected: Admin rejects
    assigned --> under_repair: Owner starts
    under_repair --> completed: Ordinary result
    under_repair --> awaiting_followup: Unrepairable
    awaiting_followup --> completed: Follow-up done and owner finalizes
    new --> duplicate: Admin links
    reviewed --> duplicate: Admin links
    assigned --> duplicate: Stop redundant work and link
    under_repair --> duplicate: Stop redundant work and link
    duplicate --> reviewed: Admin separates
    completed --> reviewed: Incorrect or incomplete closure
    rejected --> reviewed: Admin corrects rejection
```

Duplicate closure follows the primary report without changing state `duplicate`; the response includes the primary report's effective resolution status. A link made after work has begun is permitted only after an admin stops the redundant assignment with a reason, not by removing prior findings.

| From → to | Trigger / actor | Guard | Effect |
|---|---|---|---|
| — → new | Clinician finalizes report / system on damaged return | All attachments clean; final manifest; identity not previously accepted | Report, hold, admin notification, and audit commit together |
| new → reviewed | Admin reviews | Priority and note | Problem hold remains |
| new/reviewed → rejected | Admin rejects | Reason required | Release only this report's hold; other asset holds remain |
| reviewed → assigned | Admin selects technician | Exactly one active responsible technician | Task/assignment and WhatsApp work created atomically |
| assigned → under_repair | Technician starts | Assignment still active | Progress/start timestamp |
| assigned/under_repair → same state | Admin reassigns technician | Reason; recipient active | End old assignment; retain history; notify new recipient |
| under_repair → completed | Technician completes | Result/findings; not awaiting follow-up | Close work; fitness is not assumed automatically |
| under_repair → awaiting_followup | Technician declares unrepairable | Diagnosis and recommendation | Remains open and held |
| awaiting_followup → same state | Admin records follow-up completion | Evidence of execution, not merely a plan | Final administrative note; does not change technical findings |
| awaiting_followup → completed | Technician finalizes | Follow-up completion already recorded | Report complete; `unfit` remains unless another valid result exists |
| new/reviewed/assigned/under_repair → duplicate | Admin links | Same primary asset/incident, not itself duplicate; stop redundant work first | Preserve evidence/reporter; follow primary work/resolution |
| duplicate → reviewed | Admin removes link | Reason | Independent report and hold restored; new task through assignment |
| completed/rejected → reviewed | Admin reopens | Incorrect/incomplete closure; reason | Preserve old assignment; new assignment required before progress |
| Non-duplicate state → same state | Reporter requests withdrawal | Own report; reason | Request to admin; not deletion or release of hold |
| Report state → rejected / unchanged | Admin decides withdrawal request | Reason and current report/task state; preserve findings | Accept by recording rejection/disposition; decline leaves report and hold intact; never delete history |

### Technician tasks and schedule results

| From → to | Trigger / actor | Guard | Effect |
|---|---|---|---|
| — → pending_assignment | Admin receives return/recovery | Valid equipment and incident source | Required inspection holds loans, even before technician assignment |
| —/pending_assignment → assigned | Admin selects responsible technician | Active technician employee | Unique assignment and notification |
| assigned → in_progress | Technician starts | Assignment active | Progress/ETA/notes |
| in_progress → awaiting_followup | Technician needs administrative follow-up | Diagnosis populated | Not considered complete |
| in_progress/awaiting_followup → completed | Technician finalizes | Result; follow-up completed if required | Store related fitness finding; check other holds |
| assigned/in_progress → cancelled | Admin stops redundant task | Reason and replacement/primary work if needed | History retained; cancellation does not automatically release inspection obligation |
| completed/cancelled → assigned | Admin reassigns reopened report work | Report legitimately reopened; new assignment history | Resume the existing related task with a new accountable assignment, preserving previous completion |
| Schedule → execution result | Technician records result | Valid source/cycle | Any technician may record schedule results; only the owner of the related task may assess fitness |

## Loans

Canonical native diagram: [loan-state.drawio](loan-state.drawio), pages **Approval and handover** ([PNG](../diagrams/loan-state-1.png)) and **Return and loss** ([PNG](../diagrams/loan-state-2.png)). `overdue` and `not picked up` are date-derived statuses, not history-changing transitions.

```mermaid
stateDiagram-v2
    accTitle: Hospital equipment loan lifecycle
    accDescr: Final approval allocates one exclusive slot; receipt or formal loss settlement ends custody, independently of mandatory subsequent inspection.
    [*] --> pending_unit: Unit approval required
    [*] --> pending_final: No unit stage
    pending_unit --> pending_final: Unit head approves
    pending_final --> reserved: Final approval and G-LOAN
    reserved --> active: Handover and G-LOAN
    active --> returned: Admin receives equipment
    active --> loss_pending: Loss recorded
    loss_pending --> loss_settled: Hospital decision attached
    loss_pending --> returned: Recovered and received
    pending_unit --> rejected: Unit rejects
    pending_final --> rejected: Final rejects
    pending_unit --> cancelled: Cancel before handover
    pending_final --> cancelled: Cancel before handover
    reserved --> cancelled: Cancel and release
    pending_final --> pending_unit: Using unit changes
    reserved --> pending_unit: New route requires unit
    reserved --> pending_final: New route has no unit stage
    returned --> [*]
    loss_settled --> [*]
    rejected --> [*]
    cancelled --> [*]
    note right of returned
        Inspection is mandatory.
        Assignment may follow.
        No new loan until fit.
    end note
    note right of loss_settled
        Not a physical return.
        Later recovery is a new event.
    end note
```

| From → to | Trigger / actor | Guard | Effect |
|---|---|---|---|
| — → pending_unit/pending_final | Active employee submits | Own stase or active mandate; online; valid destination/date | Determine route from user unit; no reservation created |
| pending_unit → pending_final | User-unit head approves | Correct stase scope; not requester/self-manager | Record decision and route snapshot |
| pending_final → reserved | Admin / IPSRS head only for exception | `G-LOAN`; prior-stage approval valid | Acquire exclusive asset slot; audit |
| pending_unit/pending_final → rejected | Approver for relevant stage | Reason and stage authority | Final; cannot be reopened |
| pending_unit/pending_final/reserved → cancelled | Eligible manager or admin | Before hand-over; admin must give reason | Release reservation; final |
| reserved → active | Admin hands over | `G-LOAN`; recipient/room/condition/dueAt | Record actual time, location, and user unit; slot remains held |
| active → returned | Admin receives return | Actual location/condition/time populated | End borrower obligation; require inspection; if damaged, create related report with one inspection task |
| active → loss_pending | Admin records loss | Reason, time, incident information | Slot remains held; location marked lost |
| loss_pending → returned | Admin receives recovered equipment | Equipment actually received; location/condition | Required inspection as for ordinary return |
| loss_pending → loss_settled | Admin records hospital decision | Clean attached document required | Close as loss, not return; loss continues to hold equipment |
| pending_unit/pending_final/reserved → pending_unit/pending_final | Admin changes asset user unit | Recalculate route; asset lock | Invalidate relevant approvals; release reservation; requester/borrower stase unchanged |
| Running state → same state | Admin reassigns manager | New manager eligible for borrower unit | Requester/decision history retained |
| active → active | Manager proposes extension | Reason/new date > dueAt | Proposal pending; old dueAt remains |
| active → active | Admin approves/rejects extension | Current loan/proposal version; cannot approve own proposal | If approved, update dueAt with audit; if rejected, leave unchanged |

## Vendor service

| From → to | Trigger / actor | Guard | Effect |
|---|---|---|---|
| — → requested | Responsible technician requests vendor | Related to existing task/schedule; vendor has no account | Request, not a new report |
| requested → approved | Admin records external approval | IPSRS head identity, time, channel/reference, note; evidence optional | Loan hold; approval is not proof of vendor receipt |
| approved → outbound | Admin records equipment departure | No active clinical loan; service location/technician mover | External location; movement history |
| outbound → returned | Admin receives from vendor | Actual receiving room, condition, time | Related technician inspection required before equipment is fit again |
| requested/approved → cancelled | Admin cancels | Reason; no unaccounted actual movement | Release only this service hold |
| outbound → approved/cancelled | Admin corrects outbound record | Actual location verified; correction reason | Preserve original event and correction; not vendor return |
| approved → returned | Admin closes on-site service | Vendor work completed at hospital; internal results/evidence | No fictitious outbound movement; fitness remains an assigned technician's assessment |

## Schedule, upload, queue, and background-work cycles

| Object / transition | Actor and guard | Effect / conflict |
|---|---|---|
| New schedule → operationally active | Technician proposes obligation/source; admin verifies | Initial activation cannot bypass interval approval |
| Pending proposal → approved/rejected | Admin, verified vendor/requirement document | Old version applies until approved; record before/after/effective date |
| Open cycle → successful result | Technician records actual execution and evidence | Create next cycle from actual date, limited by certificate/requirement; cancel obsolete reminders |
| Open cycle → failed result | Technician records failed execution | Retain failed attempt; do not extend calibration validity; a later corrective attempt may use the same unresolved cycle |
| Upload → quarantined → clean/rejected | API then local scanner | Reader/cache only for clean files; scan failure is not clean |
| Effective SOP → replaced/withdrawn | Authorized admin/technician, clean effective replacement required | Retain old versions; offline copies may persist until reconnect |
| Active photo grant → revoked/expired | IPSRS head / time | Deny online access; clear cache on reconnect or locally known expiry |
| Draft → queued → sending | Owner, successful local storage, open session | Encrypt fields/photos before claiming storage succeeded |
| sending → uncertain | Connection loss/timeout | Retain ciphertext and identity; check server status first |
| sending/uncertain → blocked | Server rejection / attachment failure | Show reason; retry or repair only after confirming non-acceptance |
| sending/uncertain → acknowledged | Server returns report identity and final hash | Persist local acknowledgement first, then clear payload |
| Open queue → locked | Logout/expiry/restart | Discard in-memory key; retain ciphertext; original account must log in online to unlock |
| Job queued → leased | Worker, due time reached, no valid existing lease | Claim with `SKIP LOCKED`, lease, and ownership token |
| leased → succeeded/queued/failed | Worker with valid lease token | Record attempt/outcome; queue a bounded retry or mark exhausted; maximum/backoff per technical design |
| Expired leased → queued | Recovery worker after lease expiry/process death | Recovery creates no second source task; WhatsApp may already have been sent |
| Pending reminder → cancelled | Schedule completed/changed or recipient ineligible | Recheck before send; coalesce backlog to one latest reminder |

## Traceability and boundaries

| Group | SRS | Invariants |
|---|---|---|
| Identity/authority | REQ-FUNC-001–005, REQ-SEC-002–005 | INV-01–06 |
| Inventory/location/vendor | REQ-FUNC-006–007, REQ-FUNC-011 | INV-07–17 |
| Scheduling | REQ-FUNC-013–014, REQ-COMP-001 | INV-18–20, INV-35–36 |
| Loans | REQ-FUNC-015–016 | INV-21–27 |
| Queue and files | REQ-FUNC-008–010, REQ-FUNC-017–018, REQ-REL-001–002 | INV-28–34 |
| Audit and job recovery | REQ-FUNC-012, REQ-FUNC-020, REQ-OBS-001 | INV-35–37 |