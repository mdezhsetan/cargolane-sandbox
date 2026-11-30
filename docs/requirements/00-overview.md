# CargoLane product requirements: overview

CargoLane Inc. is a parcel and freight carrier headquartered in Miami, Florida. Business customers use the CargoLane
platform to quote, book, track and pay for shipments from the United States to the US, Canada, Mexico and the
Caribbean. CargoLane staff use the same platform to run operations: dispatching drivers, managing warehouse stock and
invoicing customers.

These documents are the **specification you test against**. When the application behaves differently from a
requirement, that is a defect. When a requirement is unclear or missing, that is worth a question to your mentor
(and a note in your test report).

Every requirement has an ID such as `SHP-012`. Use these IDs in your test cases, defect reports and traceability
matrix.

| Document | Module | Switched on with |
|---|---|---|
| [01 Accounts and sign-in](01-accounts-and-sign-in.md) | Core | always on |
| [02 Customers and address book](02-customers-and-address-book.md) | Core | always on |
| [03 Shipments](03-shipments.md) | Core | always on |
| [04 Rates and quotes](04-rates-and-quotes.md) | Rates | `FEATURE_RATES` |
| [05 Tracking and notifications](05-tracking-and-notifications.md) | Tracking | `FEATURE_TRACKING` |
| [06 Warehouse and inventory](06-warehouse-and-inventory.md) | Warehouse | `FEATURE_WAREHOUSE` |
| [07 Fleet and dispatch](07-fleet-and-dispatch.md) | Fleet | `FEATURE_FLEET` |
| [08 Invoicing and payments](08-invoicing-and-payments.md) | Invoicing | `FEATURE_INVOICING` |
| [09 Dashboard and reports](09-dashboard-and-reports.md) | Reports | `FEATURE_REPORTS` |
| [10 Webhooks](10-webhooks.md) | Webhooks | `FEATURE_WEBHOOKS` |
| [11 Test support and tools](11-test-support-and-tools.md) | Sandbox only | always on in the sandbox |

Prices are calculated by the rating engine described in document 04 even when the Rates module is switched off; the
module only adds the quoting screens and APIs.

## General rules

- **GEN-001** All amounts are in US dollars (USD) with 2 decimals. Rounding is "half up" to the cent
  (0.005 becomes 0.01).
- **GEN-002** CargoLane's business time zone is US Eastern Time (America/New_York). "Today", cut-off times and
  dates in emails use Eastern Time. Times in the web app are shown as `MM/DD/YYYY h:mm AM/PM ET`.
- **GEN-003** Dates are shown as `MM/DD/YYYY` in the web app, PDFs and emails. The API uses ISO 8601
  (`2026-12-01`, `2026-12-01T14:30:00Z`).
- **GEN-004** Every user chooses a unit system in their profile: **Imperial** (pounds, inches) or **Metric**
  (kilograms, centimetres). Forms accept and screens show weights and dimensions in the user's units. Conversion:
  1 lb = 0.45359237 kg, 1 in = 2.54 cm.
- **GEN-005** Carrier holidays (no pickups, not counted as business days): New Year's Day, Memorial Day,
  Independence Day, Labor Day, Thanksgiving Day and Christmas Day. A holiday on a Saturday is observed on the Friday
  before; a holiday on a Sunday on the Monday after.
- **GEN-006** Business days are Monday to Friday excluding carrier holidays.
- **GEN-007** Lists show 20 rows by default; users can choose 10, 20, 50 or 100 rows per page.

## Roles

| Role | Who | Main abilities |
|---|---|---|
| Administrator (`ADMIN`) | CargoLane IT and managers | Everything, including users, settings and the audit log |
| Dispatcher (`DISPATCHER`) | Operations staff | Customers, shipments, scans, holds, fleet and routes |
| Warehouse clerk (`WAREHOUSE_CLERK`) | Warehouse staff | Products, stock movements, cycle counts; reads shipments |
| Driver (`DRIVER`) | Drivers | Only the "Today's route" driver view |
| Finance (`FINANCE`) | Accounts receivable | Customers' credit and tax settings, invoices, payments; reads shipments |
| Customer (`CUSTOMER`) | Users of a business customer | Their own company's shipments, quotes, addresses, invoices and webhooks |

- **GEN-010** A customer user can only see and change data that belongs to their own customer account. Requesting
  another customer's record behaves as if the record does not exist (HTTP 404).
- **GEN-011** Menu items a role cannot use are not shown. Opening such a page directly shows "You don't have access
  to this page".
- **GEN-012** Menu items and pages of a module that is switched off are not shown; its API endpoints return
  404 with code `MODULE_DISABLED`.

## API conventions

- **API-001** The REST API is documented at `http://localhost:8080/swagger-ui` (OpenAPI at `/v3/api-docs`).
- **API-002** Authentication uses a bearer access token from `POST /api/auth/login`, valid for 15 minutes.
  A refresh token (7 days, single use) gets a new pair from `POST /api/auth/refresh`.
- **API-003** Errors use the RFC 7807 `application/problem+json` format with `status`, `title`, `detail`, a
  machine-readable `code` and, for validation errors, an `errors` array of `{ "field", "message" }`. Field names are
  JSON paths, for example `destination.postalCode` or `parcels[0].weight`.
- **API-004** Status codes: 200/201 success, 204 success without body, 400 invalid input (`VALIDATION_FAILED`,
  `MALFORMED_REQUEST`), 401 not signed in or token expired, 403 role not allowed, 404 not found, 409 conflict with
  the current state (for example an invalid status change or a duplicate), 422 business rule violated (for example
  credit limit exceeded), 423 account locked, 429 too many requests.
- **API-005** A form receives all its validation errors in one response.
- **API-006** Paginated lists accept `page` (0-based), `size` (1 to 100, default 20) and `sort` (`field,asc` or
  `field,desc`) and return `{ content, page, size, totalElements, totalPages }`. Invalid paging values return 400.

## Demo data

The sandbox starts with realistic demo data relative to today's date: around 150 shipments in every status, nine
business customers, staff users for every role, quotes, and data for the optional modules. All demo accounts use the
password **`Password123`**. See the README for the account list. `POST /api/test-support/reset` restores the demo data
at any time (see document 11).
