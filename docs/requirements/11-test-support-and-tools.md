# 11 Test support and tools

The sandbox includes tools that real test environments often have, so you can test time-based rules, emails, the
database and webhooks without waiting or guessing.

## Reset the demo data

- **TST-001** `POST http://localhost:8080/api/test-support/reset` (no sign-in) deletes all data, recreates the demo data
  and sets the clock back to real time. It takes a few seconds. Use it before an automated test run so every run
  starts from the same state.
- **TST-002** Demo data is generated relative to today's date, so dates move with the calendar but the *shape* of
  the data (customers, users, statuses, amounts) stays the same after every reset.

## Control the business clock

CargoLane rules depend on time: lockouts (15 minutes), reset links (30 minutes), pickup cut-offs (5:00 PM ET), Same-Day
cut-off (12:00 PM ET), quote expiry (7 days), invoice due dates, licence expiry dates. Instead of waiting, move the
clock.

- **TST-010** `GET /api/test-support/clock` shows the current business time and whether it was moved.
- **TST-011** `PUT /api/test-support/clock` with one of:
  - `{"now": "2026-12-01T11:59:00"}` — local Eastern Time
  - `{"now": "2026-12-01T16:59:00Z"}` — an exact UTC instant
  - `{"advanceMinutes": 16}`, `{"advanceHours": 2}`, `{"advanceDays": 8}` (can be combined, negative values go back)
- **TST-012** `DELETE /api/test-support/clock` returns to real time.
- **TST-013** While the clock is moved, the web app shows the business time in the top bar marked "(test clock)".
- **TST-014** Access tokens (15 minutes) use real time, not the business clock, so moving the clock does not sign you
  out.

## Run background jobs now

- **TST-020** `GET /api/test-support/jobs` lists the jobs; `POST /api/test-support/jobs/{name}` runs one immediately and
  returns a short result:

  | Job | What it does | Module |
  |---|---|---|
  | `carrier-tick` | Moves eligible shipments one step forward, as the carrier network simulator does | Core |
  | `overdue-invoices` | Marks unpaid invoices past their due date as overdue and sends reminders | Invoicing |
  | `low-stock-scan` | Re-checks low-stock alerts for all products | Warehouse |
  | `webhook-retries` | Sends all pending webhook deliveries now, without waiting for the retry delay | Webhooks |

## Carrier network simulator

- **TST-030** With `CARRIER_SIMULATOR=normal` (every minute) or `fast` (every 10 seconds) in `.env`, booked shipments
  move through the network on their own: picked up, in transit, at hub, out for delivery, delivered. About 1 in 10
  deliveries fails first. Shipments on a driver's route and shipments on hold are not moved.

## Email (Mailpit)

- **TST-040** Every email CargoLane sends is caught by Mailpit at `http://localhost:8025`. Nothing leaves your
  computer. Mailpit also has an API (`http://localhost:8025/api/v1/messages`) that automated tests can use to read
  verification and reset links.

## Database (read-only)

- **TST-050** Connect with any SQL client or Adminer (`http://localhost:8081`): system PostgreSQL, server `db` (from
  Adminer) or `localhost:5432` (from your computer), database `cargolane`, user `qa_reader`, password `qa_reader`.
- **TST-051** `qa_reader` can read all business tables but cannot change data and cannot read password hashes or
  tokens.

## Webhook inbox

- **TST-060** The webhook inbox at `http://localhost:8090` receives and shows webhooks. Register endpoints in CargoLane
  as `http://webhook-inbox:8090/hooks/<any-name>` (the API reaches the inbox by its container name). Special names:
  `fail-500` and `fail-410` always fail with that status, `slow` answers after 8 seconds, `flaky` fails twice per event
  and then succeeds; `?status=503` forces any status.
- **TST-061** The inbox can check the `X-CargoLane-Signature` header when you enter the endpoint's secret.
