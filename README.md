# SIMRS — Hospital Medical Equipment Management System

A responsive web application and Progressive Web App (PWA) for centralized hospital medical and supporting equipment management. It provides a single source of truth for inventory, QR-based quick lookup, offline-capable issue reporting, maintenance and calibration tracking, equipment loans, SOPs/manuals, and audit history.

> **Status:** Design baseline v0.3 — documentation and submodule workspace. Requirements and architecture documents remain drafts pending institutional validation.

---

## Key Features

- **Centralized Equipment Inventory & QR Lookup:** Track medical and supporting equipment across buildings, floors, rooms, and organizational units (*stase*), with mobile QR scanning for rapid access.
- **Offline-Capable Issue Reporting:** Clinicians can view cached equipment details and queue damage or error reports offline, with encrypted local storage and automatic synchronization once connectivity returns.
- **Technician Work & Vendor Tracking:** Assign issue reports, track repair progress, record vendor service evidence, and manage technical tasks.
- **Maintenance & Calibration Schedules:** Plan and monitor asset-specific preventive maintenance and calibration intervals.
- **Equipment Loans & Approvals:** Manage borrowing requests, multi-level approvals (Head of *Stase*, Admin/IPSRS), reservations, handovers, returns, and post-return technical inspections.
- **Manuals, SOPs & Audit Trail:** Store equipment documentation and maintain traceable operational history, admin dashboards, WhatsApp assignment notifications, and CSV exports.

---

## Architecture & Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend (`web/`)** | TanStack Start, TypeScript, PWA, TanStack Query, Axios, Zod, Redux |
| **Backend (`be/`)** | Elysia, Bun, TypeScript, Prisma |
| **Database** | PostgreSQL (business data, sessions, audit logs, persistent jobs) |
| **Deployment Target** | Fedora Server, rootless Podman, systemd / Quadlet |

---

## Repository Structure

```text
simrs/
├── be/                     # Backend submodule (nashirabbash/simrs-be)
├── web/                    # Frontend submodule (nashirabbash/simrs-web)
├── docs/
│   ├── requirements/       # PRD.md, SRS.md
│   ├── system-design/      # architecture.md, technical-design.md, api/, database/, decisions/, diagrams/, domains/
│   ├── agents/             # Agent workflow & issue-tracker guides
│   └── brief-ui-ux.pdf     # UI/UX brief
├── AGENTS.md               # Agent rules and documentation entry points
├── CHANGELOG.md            # Repository changelog
├── CODING_STANDARDS.md     # Lint, architecture, and runtime standards
└── CONTEXT.md              # Canonical domain glossary
```

---

## Getting Started

### 1. Clone with Submodules

```bash
git clone --recurse-submodules https://github.com/nashirabbash/simrs.git
cd simrs
```

If you already cloned the repository without submodules:

```bash
git submodule update --init --recursive
```

### 2. Quality Checks

As defined in [CODING_STANDARDS.md](CODING_STANDARDS.md), run linting and type/code checks from both `be/` and `web/`:

```bash
bun run lint
bun run check
```

Use `bun run format` to format code with Prettier.

---

## Documentation

- **Product Requirements:** [docs/requirements/PRD.md](docs/requirements/PRD.md)
- **Software Requirements Specification:** [docs/requirements/SRS.md](docs/requirements/SRS.md)
- **System Architecture:** [docs/system-design/architecture.md](docs/system-design/architecture.md)
- **Technical Design:** [docs/system-design/technical-design.md](docs/system-design/technical-design.md)
- **API Contract:** [docs/system-design/api/openapi.yaml](docs/system-design/api/openapi.yaml)
- **Database Design:** [docs/system-design/database](docs/system-design/database)
- **Domain Glossary:** [CONTEXT.md](CONTEXT.md)
- **Coding Standards:** [CODING_STANDARDS.md](CODING_STANDARDS.md)
