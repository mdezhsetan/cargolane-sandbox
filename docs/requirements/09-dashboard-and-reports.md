# 09 Dashboard and reports (`FEATURE_REPORTS`)

## Dashboard

- **RPT-001** Administrators, dispatchers, finance users and warehouse clerks have a dashboard. It refreshes every
  minute and shows only the groups that fit the user's role and the modules that are switched on:

  | Group | Roles | Figures |
  |---|---|---|
  | Operations | Admin, Dispatcher | Booked today; in the network (picked up up to out for delivery, plus failed attempts); delivered today; exceptions (on hold + failed attempt); on-time delivery % over the last 30 days |
  | Finance | Admin, Finance (Invoicing on) | Invoiced this month (issued, not void); payments received this month; open balance; overdue balance and number of overdue invoices |
  | Warehouse | Admin, Warehouse clerk, Dispatcher (Warehouse on) | Open low-stock alerts; units on hand; open cycle counts; stock movements today |
  | Fleet | Admin, Dispatcher (Fleet on) | Routes today; drivers on the road; % of today's stops completed |

- **RPT-002** **On time** means delivered on or **before** the estimated delivery date (Eastern Time). On-time % =
  on-time deliveries ÷ all deliveries in the period × 100, rounded to 1 decimal.
- **RPT-003** Charts: shipments booked per day for the last 14 days (days without bookings show 0), active shipments by
  status, and revenue per month for the last 6 months (invoiced revenue for finance users when invoicing is on,
  otherwise booked shipment totals).

## Reports

All reports take a date range with both days included (Eastern Time), at most 366 days; "to" can't be before "from"
(400). Every report has a totals row and can be downloaded as CSV with the same filters.

- **RPT-010** **Shipments** (Admin, Dispatcher, Finance): shipments booked in the period, excluding drafts and cancelled
  shipments, grouped by day, service, status, customer or destination state (country for international). Columns:
  shipments, parcels, billable weight (lb), revenue and average revenue per shipment.
- **RPT-011** **Sales tax** (Admin, Finance): per destination state with tax, for shipments booked in the period: rate,
  number of shipments, taxable amount and sales tax charged.
- **RPT-012** **Receivables aging** (Admin, Finance, Invoicing on): open invoice balances per customer as of today, in
  buckets: not due yet, 1–30, 31–60, 61–90 and more than 90 days past the due date. The buckets add up to the total.
- **RPT-013** **Delivery performance** (Admin, Dispatcher): deliveries in the period per service: delivered, on time,
  late, on-time %, failed delivery attempts and average days from pickup to delivery.
