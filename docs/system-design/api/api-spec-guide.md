# API Specification: SIMRS Equipment Management

## Version and status

- **Version:** 1.0.0 (draft)
- **Base path:** `/api/v1`
- **Format:** JSON request/response bodies using camelCase; CSV only for authorized exports.
- **Authentication:** Same-origin browser session cookie `__Host-simrs_session`; no bearer token.
- **Owner:** Project owner/author
- **Last updated:** 2026-11-18

## Purpose and boundaries

This contract defines the versioned Elysia HTTP API for the single-hospital equipment-management application. It covers authentication, inventory, reports, schedules, loans, controlled files, notifications, administration, and exports. The UI uses this API as its sole business backend. Vendors have no accounts; employee refresh is a controlled operator seed/update process, not an HR API.

This is a design contract, not evidence of implementation, institutional approval, production security validation, or compatibility with a running deployment. Open operational gates include HTTPS and trusted certificates, scanner availability, approved employee-data refresh, confidential activation/reset delivery, WhatsApp credentials and templates, backup target and key custody, and verified applicable legal/policy sources.

Wire schemas and operation details are in [OpenAPI 3.0.3](openapi.yaml). Physical persistence is authoritative in [`database/schema.sql`](../database/schema.sql); transition guards are defined in [`domains/state-transition-table.md`](../domains/state-transition-table.md) and [`domains/invariants.md`](../domains/invariants.md); integration boundaries are in [`technical-design.md`](../technical-design.md). These sources have distinct responsibilities; do not duplicate their full schemas here.

## Authentication and request security

The server issues an opaque `__Host-simrs_session` cookie with `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, and no `Domain`. The database stores only its digest. Sessions use 30-minute idle and 12-hour absolute expiry; every server action rechecks current account status and authorization. Role or stase changes revoke sessions atomically. Activation codes expire after 10 minutes and allow at most five attempts. Admin-created temporary passwords expire after 24 hours and require password change. Passwords accept 15–128 Unicode code points without truncation; Argon2id parameters are engineering defaults pending security validation.

Every state-changing authenticated request sends `X-CSRF-Token` and a same-origin `Origin`; the server validates both. Login and public registration also require `Origin` validation. Registration and repeated-failure login use CAPTCHA. No API returns a static or publicly accessible file URL. Protected responses use `Cache-Control: no-store`.

Draft rate-limit defaults are five failed logins per account and IP in 15 minutes before CAPTCHA, 20 attempts per IP in 15 minutes with a 15-minute block, and five registrations per IP per hour. Limits return `429` with `Retry-After`. These are reviewable engineering defaults, not institutional policy.

## Authorization model

Server authorization applies to every operation, independently of UI visibility. Accounts have exactly one primary role: `admin`, `technician`, or `clinician`. A head-of-stase appointment grants only a current-using-stase loan approval step; a loan mandate grants only the employee/stase/period scope recorded. Common online loan-request eligibility is a separate capability for active employees, not role inheritance. No person may approve their own request.

Admins manage hospital-wide inventory and accounts, review reports, manage controlled documents, and record final loan decisions. A requesting head of stase requires the designated Head of IPSRS for final approval; only that requester's own unit-approval stage is skipped. If no active designated IPSRS official or acting official exists, the route waits rather than allowing an ordinary-admin bypass. A head-of-stase appointment alone does not grant admin or other role features.

Technicians read technical history and update assigned tasks. Any technician may record schedule results and make schedule proposals. Only the technician assigned to a task may assess asset fitness through that task; technical history does not grant access to report photos. Clinicians submit their own reports, read authorized inventory, and request loans online. An employee may borrow only for their active or explicitly mandated stase, never personally.

Resource checks are part of authorization: report reporter/admin/current assignee for photos; otherwise an unexpired explicit Head of IPSRS grant for that employee and report. Asset history, global technical views, and task metadata never bypass this photo ACL. Loan approvals are limited to the current approval route. Task, schedule, report, upload, document, grant, notification, and vendor-service operations enforce their own resource relationship. Inaccessible resources may return `404` to avoid disclosure.

## Common HTTP contract

### Headers and versioning

- All write operations on an authenticated session require `X-CSRF-Token` and validated `Origin`.
- Durable report submission identity is the caller-generated UUIDv4 `clientSubmissionId`; retries preserve the same identity and canonical payload.
- Other commands use natural idempotency only where their operation is intrinsically idempotent; this contract promises no generic command-receipt store.
- Mutable resources return a positive `version`. Edit/transition requests include `expectedVersion`; stale versions return `409 VERSION_CONFLICT`. The server never merges or overwrites stale forms automatically.
- JSON fields use camelCase. Unknown write properties are rejected. UUIDv4 identifiers are opaque and grant no authority.
- Timestamps are UTC RFC3339. Schedule due dates use `YYYY-MM-DD` and the deployment's required IANA `HOSPITAL_TIME_ZONE`.

### Pagination, ordering, and examples

Collection endpoints use `page` (default 1) and `pageSize` (default 20, maximum 100). Results sort by stable `(createdAt, id)` order. A page response contains `items`, `page`, `pageSize`, `total`, `hasMore`, and `sort`.

Example: `GET /api/v1/assets?page=2&pageSize=20&category=medical` returns:

```json
{
  "items": [
    {
      "id": "8a190f8e-9d4d-4fac-90bf-21b8786c42ab",
      "name": "Demo infusion pump",
      "category": "medical",
      "lifecycle": "active",
      "fitness": "fit",
      "version": 3,
      "createdAt": "2026-11-18T09:15:00Z"
    }
  ],
  "page": 2,
  "pageSize": 20,
  "total": 41,
  "hasMore": true,
  "sort": "createdAt,id"
}
```

### Errors

Errors use `{ "error": { "code", "message", "details", "requestId" } }`. `requestId` is a UUID and `details` is a structured array. Common statuses:

| HTTP | Meaning | Typical codes / client action |
|---|---|---|
| 400 | Malformed request | `BAD_REQUEST`; correct request syntax. |
| 401 | Missing, expired, or invalid session | `UNAUTHENTICATED`; sign in again. |
| 403 | Authenticated but forbidden, or invalid CSRF/origin | `FORBIDDEN`, `CSRF_INVALID`; do not retry without correcting authority/token. |
| 404 | Missing or inaccessible resource | `NOT_FOUND`; do not infer existence. |
| 409 | Stale version, state, unique-slot, idempotency, or manifest conflict | `VERSION_CONFLICT`, `STATE_CONFLICT`, `IDEMPOTENCY_CONFLICT`; reload or reconcile authoritative status. |
| 413 | Upload exceeds 100,000,000 bytes | `FILE_TOO_LARGE`; choose an allowed-size file. |
| 415 | Unsupported or mismatched content | `UNSUPPORTED_MEDIA_TYPE`; use allowed PDF/JPEG/PNG/WebP content. |
| 422 | Field or business-rule validation failure | `VALIDATION_ERROR`; display field/business details. |
| 429 | Rate limit reached | `RATE_LIMITED`; honor `Retry-After`. |
| 503 | Required dependency unavailable | `DEPENDENCY_UNAVAILABLE`; retain queued payload and reconcile before retry. |

### Rate limits and retry

Honor `Retry-After` on `429`. For uncertain report submissions, query status before changing, deleting, or discarding local data; retain the same `clientSubmissionId` for identical retries. External messaging outcomes can be ambiguous and may duplicate on retry; the API records delivery attempts and provider outcomes without claiming exactly-once delivery.

## Operation groups

The OpenAPI file is the complete endpoint inventory and schema source. It defines concrete request/response bodies and operation-level `x-permissions` for:

- Authentication, activation, registration, password change, account administration, temporary-password reset, and owner-only online queue unlock.
- Durable staged report submissions, manifest revision, single-file private streaming upload, finalization, and authoritative status recovery.
- Report review, assignment/reassignment, task progress/findings, administrative follow-up, withdrawal request/decision, duplicate attachment/detachment, and reopening.
- Inventory, QR lookup, asset history, stase/building/floor/room, vendors, schedules/results/proposals, and administrative dashboard/audit/export.
- Loan request, current unit/final approval routes, no-show cancellation, handover/return, post-return inspection, extension, loss settlement, and rediscovery.
- Vendor service request, external approval record, outbound/return movement, and audited correction.
- Controlled file upload/download, document effective revisions and withdrawal, scoped photo grants, notifications, and delivery retry.

No generic object-write endpoint exists. Role-specific ordinary access and common loan privilege remain separate. CSV exports are admin-only and neutralize formula-leading cells.

## Durable offline report submission

The client generates one UUIDv4 `clientSubmissionId` per logical report and retains it across retries. A staged submission is not yet a report and creates no report notification. The manifest has a revision; each photo has a client item ID, declared type, size, and SHA-256. Upload one file per authenticated streaming request, at most 100,000,000 bytes. Files remain private and quarantined until content validation and malware scanning succeed; unavailable or failed scanning cannot publish a file.

Before finalization, the owner may replace the manifest only with an expected version and manifest revision. Finalization requires every manifest photo to be clean. A successful finalize binds the logical submission and canonical payload hash permanently. An identical retry returns the existing acknowledgement; changed content with the same identity returns `409`. The acknowledgement includes `acceptedReportId` and canonical hash. Persist both locally before removing the encrypted queue payload. After an uncertain send, reconcile status first. If no acceptance exists, the client may retry or revise; accepted content cannot be silently changed or discarded.

## File access and retention behavior

Documents are PDF manuals/SOPs; report photos and allowed evidence use PDF, JPEG, PNG, or WebP as applicable. Each file is limited to 100,000,000 bytes. Upload uses quarantine, hash/content validation, and fail-closed scanning. Bytes are immutable; metadata refers to a private storage key not supplied by clients. Downloads stream through an authenticated API path with owner/link authorization on every read and `no-store`; no static URL is exposed.

Report photo access defaults to reporter, admin, and current assigned technician. Other access requires an explicit per-employee/per-report Head of IPSRS grant with reason and expiry; grants can be revoked. Broad technical history never grants photo access. Effective document replacement preserves prior revisions. Withdrawal requires a clean effective replacement; history is retained and authorized versions remain independently protected.

## Background deliveries and exports

In-app notifications are recipient-scoped. WhatsApp task/reminder delivery is an external dependency; failed or exhausted deliveries retain attempt/provider outcomes and admins may retry after current recipient/cycle validation. Send timeout is 20 seconds; jobs use bounded retries and lease recovery as specified in the technical integration design. Do not represent external delivery as exactly-once.

Admin exports cover assets, reports, loans, schedules, and schedule results. Filters are explicit and bounded; exported CSV values are formula-neutralized. Exports omit secrets and are returned with `Cache-Control: no-store`.

## Change control

This is draft version 1.0.0. Contract changes that alter paths, request/response schemas, statuses, role checks, or state preconditions require review by API, database, domain, and technical-design owners. Keep `openapi.yaml`, `database/schema.sql`, domain transition definitions, and technical integration design consistent. Do not claim successful parsing, runtime behavior, or institutional acceptance until separately verified.