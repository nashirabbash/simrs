<p align="center">
  <img src="docs/assets/junaraba-logo-white.svg" alt="Junaraba logo">
</p>

<h1 align="center">Junaraba</h1>

<p align="center">
  <strong>Import medical equipment records from Excel. Scan a QR code to open a record. Update the record from your phone.</strong>
</p>

<p align="center">
  <a href="https://github.com/nashirabbash/simrs/stargazers"><img src="https://img.shields.io/github/stars/nashirabbash/simrs?style=flat-square&amp;logo=github&amp;label=Stars" alt="GitHub stars"></a>
  <a href="https://github.com/nashirabbash/simrs-web#readme"><img src="https://img.shields.io/badge/Web-TanStack%20Start-2563eb?style=flat-square" alt="Web: TanStack Start"></a>
  <a href="https://github.com/nashirabbash/simrs-be#readme"><img src="https://img.shields.io/badge/API-Elysia-7c3aed?style=flat-square" alt="API: Elysia"></a>
</p>

<p align="center">
  <a href="https://junaraba.tech/"><img src="https://img.shields.io/badge/Open%20Junaraba-2563eb?style=for-the-badge" alt="Open Junaraba"></a>
  <a href="docs/assets/junaraba-demo.gif"><img src="https://img.shields.io/badge/View%20demo-c2410c?style=for-the-badge" alt="View demo"></a>
  <a href="#local-development"><img src="https://img.shields.io/badge/Run%20locally-24292f?style=for-the-badge" alt="Run locally"></a>
</p>

<p align="center">
  <img src="docs/assets/junaraba-demo.gif" alt="Junaraba demo: Import equipment records from Excel and update a record from a phone.">
</p>

## About Junaraba

Junaraba helps hospital maintenance staff manage medical equipment records and calibration certificates. The project uses RS Jiwa Menur as a case study. Each record identifies one item of equipment.

## Workflow

1. **Import equipment records.** Upload an Excel file. Review the results. Save the valid rows.
2. **Find equipment.** Search for the equipment in the dashboard or scan its QR code. Open the equipment record.
3. **Update the equipment record.** Use your phone to change the record. Add photos and calibration certificates to the record.

## Local development

### Start the web app

Install [Bun](https://bun.sh/). Then run these commands:

```bash
git clone --recurse-submodules https://github.com/nashirabbash/simrs.git
cd simrs/web
bun install
bun --bun run dev
```

Open <http://localhost:3000>. By default, the development server sends `/api` requests to `https://junaraba.tech`. Use the local API to test changes to equipment records.

### Start the local API

1. Set up a PostgreSQL database and a directory that the API can write to.
2. Set `DATABASE_URL` to the PostgreSQL connection URL. Set `SIMRS_STORAGE_DIR` to the directory path.
3. In `be/`, run `bun install`. Then run `bun run dev`. At startup, the API creates the database schema and listens on port `3000`.
4. In `web/rsbuild.config.ts`, set the web port to `3001`. Set the `/api` proxy target to `http://localhost:3000`.
5. Restart the web server. Open <http://localhost:3001>.

## Architecture

### System

[![System architecture: Browser, TanStack Start, Elysia API, PostgreSQL, and file storage.](docs/assets/arsitektur-sistem.png)](https://app.excalidraw.com/s/1ydeIket6km/p8bHDegkTQ)

### Web app

[![Web app architecture: Dashboard, QR scanner, equipment record, Redux Toolkit, TanStack Query, and Axios.](docs/assets/arsitektur-web.png)](https://app.excalidraw.com/s/1ydeIket6km/5YSwaM8ltdJ)

### Backend

[![Backend architecture: Elysia API, equipment records, Excel import and export, photos, certificates, PostgreSQL, and file storage.](docs/assets/arsitektur-backend.png)](https://app.excalidraw.com/s/1ydeIket6km/ADkXe5I5eBu)

## Documentation

- [Product requirements](docs/PRD_Medical_Asset_Inventory_RS_Menur.md): User needs and proposed scope.
- [Inventory terms](CONTEXT.md): Equipment, equipment records, inventory numbers, and serial numbers.
- [Web app](https://github.com/nashirabbash/simrs-web#readme): TanStack Start development.
- [API](https://github.com/nashirabbash/simrs-be#readme): Elysia development and Robot Framework tests.
- [Coding standards](CODING_STANDARDS.md): Rules for code contributions.

## Contributors

[![nashirabbash](docs/assets/contributors/nashirabbash.png)](https://github.com/nashirabbash/)
[![julsanjh](docs/assets/contributors/julsanjh.png)](https://github.com/julsanjh)
[![BagusDananjaya](docs/assets/contributors/BagusDananjaya.png)](https://github.com/BagusDananjaya)
[![ariqabariq](docs/assets/contributors/ariqabariq.png)](https://github.com/ariqabariq)
[![0-Imperator-0-dot](docs/assets/contributors/0-Imperator-0-dot.png)](https://github.com/0-Imperator-0-dot)
[![rafadhiya](docs/assets/contributors/rafadhiya.png)](https://github.com/rafadhiya)
