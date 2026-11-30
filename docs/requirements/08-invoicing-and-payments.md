# 08 Invoicing and payments (`FEATURE_INVOICING`)

## Invoices

- **INV-001** Invoices have a number `INV-YYYY-NNNNNN` (sequence per year), a type (per shipment or monthly), a status
  and amounts in USD: subtotal, sales tax, total, amount paid, credited amount and **balance due = total − amount paid −
  credited amount**.
- **INV-002** Statuses: Draft → Issued → Partially paid → Paid; Issued/Partially paid → Overdue when the due date has
  passed; Issued/Overdue → Void.
- **INV-003** Finance users and administrators create invoices:
  - for **one shipment** (booked or later, not cancelled, not invoiced yet; a shipment already on an invoice is
    refused with 409 `ALREADY_INVOICED`);
  - **monthly** for a customer and month: all of the customer's shipments with a pickup date in that month that are
    booked or later, not cancelled and not invoiced yet. The month can't be in the future. When nothing is left to
    invoice: 422 `NOTHING_TO_INVOICE`.
- **INV-004** Each shipment becomes a "shipping charges" line (transport + surcharges + fuel − discount) and, when the
  shipment has declared value coverage, a separate coverage line. Line descriptions include the tracking number,
  service, parcels, route and ship date.
- **INV-005** Sales tax on an invoice is calculated **per destination state**: the taxable lines of each state are added
  up and the state's rate is applied once, rounded to the cent. Coverage lines are never taxable; shipments that were
  tax-exempt have no taxable amount. The invoice lists the tax per state.
- **INV-006** A shipment on an invoice (also a draft) is marked as invoiced. Deleting a draft or voiding an invoice
  frees its shipments so they can be invoiced again. When a shipment on a draft invoice is cancelled it is removed from
  the draft; an empty draft is deleted.
- **INV-007** Drafts can be edited (notes, max 500 characters) and deleted. Only drafts can be issued.
- **INV-008** Issuing sets the issue date to today and the due date to issue date + the customer's payment terms in
  calendar days (Due on receipt 0, Net 15, Net 30). The invoice PDF is emailed to the customer's billing email.
- **INV-009** An issued or overdue invoice without payments and credit notes can be voided with a reason (3–300
  characters). Otherwise: 409.
- **INV-010** Customer users see their own invoices once issued (not drafts) and can download the PDF.
- **INV-011** The invoice PDF shows CargoLane's details, bill-to, invoice number, dates, lines, tax per state, totals,
  payments received, balance due and payment instructions.

## Overdue invoices

- **INV-020** Every minute (and on demand with the `overdue-invoices` job), issued and partially paid invoices whose due
  date is before today become **Overdue** and the customer receives one reminder email per invoice.

## Payments

- **PAY-001** Finance users and administrators record payments by ACH, wire, check or card. Customer users can pay their
  own invoices by **card** only.
- **PAY-002** Payments are possible for issued, partially paid and overdue invoices (otherwise 409). The amount must be
  greater than 0, have at most 2 decimals and must not exceed the balance due (422 `OVERPAYMENT`: "Amount exceeds the
  balance due of USD …").
- **PAY-003** ACH and wire payments need a reference (5–30 characters); checks need the check number (3–10 digits).
  The payment date can't be in the future or before the issue date.
- **PAY-004** Card payments need a valid card number (13–19 digits, passing the Luhn check), an expiry `MM/YY` that is not
  in the past and a CVC (3 digits, 4 for American Express). Only the card brand and the last 4 digits are stored.
- **PAY-005** Test cards: `4000 0000 0000 0002` is declined ("Card declined"), `4000 0000 0000 9995` is declined
  ("Insufficient funds"). Declined payments are recorded as declined, do not change the balance and return 402
  `PAYMENT_DECLINED`. Any other valid card number is approved.
- **PAY-006** Every payment request must carry an `Idempotency-Key` header (8–64 letters, digits, `-` or `_`; missing →
  400 `MISSING_HEADER`). Repeating a request with the same key and the same body returns the original result with the
  header `Idempotent-Replayed: true` and does **not** create a second payment. The same key with a different body is
  refused (409 `IDEMPOTENCY_KEY_REUSED`). This also holds when the duplicate requests arrive at the same time.
- **PAY-007** After a payment the invoice is Paid when the balance is 0. Otherwise it is Partially paid, except that an
  overdue invoice stays Overdue while it is past its due date.
- **PAY-008** A receipt email is sent for every successful payment. Payments get a number `PAY-NNNNNN`.

## Credit notes

- **CRN-001** Finance users and administrators can credit part or all of an issued, partially paid or overdue
  invoice's balance with a reason. The amount must be greater than 0 and not exceed the balance due (422
  `CREDIT_EXCEEDS_BALANCE`). Credit notes are numbered `CN-YYYY-NNNNNN`.
- **CRN-002** A credit note reduces the balance due. When the balance reaches 0 the invoice is Paid; a partial credit
  alone does not make an invoice "Partially paid".

## Credit limit

- **INV-030** With invoicing on, the balances of draft and open invoices count towards the customer's exposure, and
  bookings that would exceed the credit limit are refused (CRD-001, CRD-002).

## Finance overview

- **INV-040** The invoices page shows the open balance, the overdue balance and payments received this month. Invoices
  can be filtered by status, customer, number and issue date range, sorted, and exported to CSV.
