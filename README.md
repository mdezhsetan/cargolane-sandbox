# CargoLane sandbox

CargoLane Inc. is a (fictional) parcel and freight carrier based in Miami, Florida. This repository runs the complete
CargoLane platform on your computer with Docker so you can practise **manual and automated software testing** on a
realistic logistics and fintech application: a web app, a REST API, a PostgreSQL database, emails and webhooks.

You don't need the source code. You test CargoLane the way testers usually do: against its requirements, as a
black box.

## What you need

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows, macOS or Linux) with at least 4 GB of
  memory available to Docker.
- Git, a browser (Chrome or Firefox) and, later, Postman or a similar API client.

## Start CargoLane

```bash
git clone https://github.com/mdezhsetan/cargolane-sandbox.git
cd cargolane-sandbox
cp .env.example .env          # Windows PowerShell: copy .env.example .env
docker compose up -d
```

The first start downloads the images and takes a few minutes. When `docker compose ps` shows everything running,
open the web app.

| What | Where |
|---|---|
| Web app | http://localhost:3000 |
| REST API documentation (Swagger UI) | http://localhost:8080/swagger-ui |
| Email inbox (Mailpit) | http://localhost:8025 |
| Database browser (Adminer) | http://localhost:8081 (system PostgreSQL, server `db`, user `qa_reader`, password `qa_reader`, database `cargolane`) |
| Webhook inbox | http://localhost:8090 |
| Health check | http://localhost:8080/api/health |

Stop with `docker compose down`. Your data is kept until you run `docker compose down -v` or reset it (below).

## Accounts

Every account uses the password **`Password123`**.

| Email | Role | Notes |
|---|---|---|
| admin@cargolane.test | Administrator | Everything, including users and settings |
| dispatch@cargolane.test | Dispatcher | Operations: shipments, scans, routes |
| warehouse@cargolane.test | Warehouse clerk | Products, stock, cycle counts |
| finance@cargolane.test | Finance | Credit, tax exemptions, invoices, payments |
| driver.mike@cargolane.test | Driver | Miami hub, imperial units |
| driver.ana@cargolane.test | Driver | Miami hub, metric units |
| driver.jamal@cargolane.test | Driver | Atlanta hub |
| former.dispatcher@cargolane.test | Dispatcher | Deactivated |
| orders@sunshine-electronics.test | Customer | Sunshine Electronics, Doral FL |
| shipping@peachtree-apparel.test | Customer | Peachtree Apparel, LLC, Atlanta GA (tax exempt in GA) |
| logistics@lonestar-tools.test | Customer | Lone Star Tools, Dallas TX |
| new.hire@lonestar-tools.test | Customer | Email not verified yet |
| ops@empire-books.test | Customer | Empire Books & Media, New York NY (expired tax exemption) |
| lena@pacific-organics.test | Customer | Pacific Coast Organics, Portland OR (metric units) |
| andre@kingston-imports.test | Customer | Kingston Imports USA, ships to Jamaica (metric units) |
| tyler@rockymountain.test | Customer | Rocky Mountain Outfitters, Denver CO |
| claire@bayou-medical.test | Customer | Bayou Medical Supply, low credit limit |
| owner@gulfbreeze-gifts.test | Customer | Gulf Breeze Gifts, suspended account |
| locked.user@sunshine-electronics.test | Customer | Locked account |

## Switch modules on

CargoLane starts with the core: accounts, customers, address books and shipments. Your mentor will ask you to
switch on more modules as you progress. Edit `.env`, set the module to `true` and run `docker compose up -d` again.

| Flag | Module |
|---|---|
| `FEATURE_RATES` | Quote calculator, saved quotes, pricing pages, discount codes |
| `FEATURE_TRACKING` | Public tracking page and email notifications |
| `FEATURE_WAREHOUSE` | Warehouses, products, stock movements, cycle counts |
| `FEATURE_FLEET` | Vehicles, drivers, route planning and the driver app |
| `FEATURE_INVOICING` | Invoices, payments, credit notes, credit limits |
| `FEATURE_REPORTS` | Dashboard and reports |
| `FEATURE_WEBHOOKS` | Webhooks for customers |
| `CARRIER_SIMULATOR` | `off`, `normal` or `fast`: shipments move through the network on their own |

The web app shows which modules are on in the API at http://localhost:8080/api/info.

## Reset, time travel and background jobs

```bash
curl -X POST http://localhost:8080/api/test-support/reset                       # restore the demo data
curl -X PUT  http://localhost:8080/api/test-support/clock \
     -H 'Content-Type: application/json' -d '{"advanceDays": 8}'                 # move the business clock
curl -X DELETE http://localhost:8080/api/test-support/clock                     # back to real time
curl -X POST http://localhost:8080/api/test-support/jobs/overdue-invoices      # run a background job now
```

Details are in [requirements/11](docs/requirements/11-test-support-and-tools.md).

## Requirements

The [requirements](docs/requirements/00-overview.md) describe how CargoLane must behave. Every rule has an ID (for
example `SHP-033`) that you can reference in test cases and defect reports.

## Upgrading

When your mentor announces a new version, set `CARGOLANE_VERSION` in `.env` (or keep `latest`) and run:

```bash
docker compose pull && docker compose up -d
```

## Troubleshooting

- **A port is already in use**: another program uses 3000, 5432, 8025, 8080, 8081 or 8090. Stop it, or change the
  left-hand port number in `docker-compose.yml` (for example `"3001:80"`).
- **The web app shows errors right after starting**: the API needs up to a minute on the first start. Check
  `docker compose logs api`.
- **Start over completely**: `docker compose down -v && docker compose up -d`.
