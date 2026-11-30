# 02 Customers and address book

## Customer accounts

- **CUS-001** A customer account has an account number `CUS-#####` (assigned automatically), company name
  (2–120 characters), optional EIN, billing email, phone, US billing address, payment terms, credit limit, status
  and optional internal notes (max 1000 characters, never shown to customer users).
- **CUS-002** The EIN (US employer identification number) is optional; when given it has the format `12-3456789`, must
  not start with `00` and must be unique across customers.
- **CUS-003** Payment terms are "Due on receipt" (0 days), "Net 15 days" or "Net 30 days". New accounts default to "Due
  on receipt" with a credit limit of USD 1,000.
- **CUS-004** Administrators, dispatchers and finance users can create customer accounts. Only administrators and
  finance users can set payment terms and credit limit; for dispatchers the defaults apply.
- **CUS-005** Staff can search customers by company name, account number or email, filter by status, and sort by
  company, account number, creation date or credit limit.
- **CUS-006** Customer users can view their own company account and change its contact and billing details, but not
  its payment terms, credit limit, tax exemption or status.
- **CUS-007** Credit limits are between USD 0 and USD 1,000,000 with at most 2 decimals. Only administrators and
  finance users can change payment terms and credit limit; every change is written to the audit log.
- **CUS-008** Administrators and finance users can suspend and re-activate a customer. A suspended customer can still
  sign in and see their shipments but cannot book shipments (API: 422 `CUSTOMER_SUSPENDED`).

## Credit

- **CRD-001** A customer's **exposure** is the total they owe or have committed: booked shipments that are not
  invoiced yet plus (when invoicing is on) the balances of draft and open invoices. **Available credit** = credit
  limit − exposure.
- **CRD-002** When invoicing is switched on, booking a shipment is refused if exposure + the shipment's total would
  exceed the credit limit (API: 422 `CREDIT_LIMIT_EXCEEDED`). The message shows the available credit.

## Sales-tax exemption

- **TAX-001** Administrators and finance users can register a sales-tax exemption certificate for a customer:
  certificate number (5–30 letters, digits or dashes), the US state it is valid in and its expiry date (not in the
  past when entered).
- **TAX-002** The exemption applies only to shipments **delivered to that state**, and only while the certificate has
  not expired. A certificate is still valid on its expiry date.
- **TAX-003** The customer page shows the certificate as "Valid" or "Expired".

## Addresses and phone numbers

CargoLane delivers to the **United States** (50 states, DC and Puerto Rico), **Canada**, **Mexico** and **Jamaica**.
Pickups are always in the United States.

| Country | Region | Postal code | Phone |
|---|---|---|---|
| United States (`US`) | 2-letter state code, e.g. `FL` | ZIP `12345` or ZIP+4 `12345-6789`; must belong to the chosen state | 10 digits, shown as `(305) 555-0123` |
| Canada (`CA`) | 2-letter province code, e.g. `ON` | `A1A 1A1` (letters D, F, I, O, Q, U are not used; space optional; stored in capitals with a space) | 10 digits, shown as `(416) 555-0123` |
| Mexico (`MX`) | State name (max 30 characters) | 5 digits | 10 digits, shown as `+52 55 1234 5678` |
| Jamaica (`JM`) | One of the 14 parishes, e.g. `St. Andrew` | must be empty (Jamaica has no postal codes) | area code 876 or 658, shown as `(876) 555-0123` |

- **ADR-001** Address line 1 (max 100), city (max 60) and country are required. Address line 2 is optional (max 100).
- **ADR-002** US ZIP codes must belong to the selected state (for example 33126 is in Florida, so "33126, GA" is
  rejected with "ZIP code 33126 is not in Georgia"). `00000` is not a valid ZIP code.
- **ADR-003** US, Canadian and Jamaican phone numbers have 10 digits; a leading `1` or `+1` is accepted. The area code
  cannot start with 0 or 1. Spaces, dashes, dots and brackets are ignored. Mexican numbers have 10 digits; a leading
  `52` or `+52` is accepted.
- **ADR-004** Emails must be valid addresses. They are stored in lower case.

## Address book

- **ADB-001** Each customer has an address book with up to **50** saved addresses. Customer users manage their own;
  administrators and dispatchers can manage any customer's address book.
- **ADB-002** A saved address has a label (required, max 60 characters, unique per customer ignoring case), contact
  name (required, max 80), optional company (max 120), the address, phone (required), optional email and whether it
  is residential.
- **ADB-003** One address can be the **default pickup address**. Choosing a new default removes the flag from the
  previous one. Only US addresses can be the default pickup address.
- **ADB-004** The address book can be searched by label, contact, company, city or postal code.
- **ADB-005** Deleting an address asks for confirmation. Shipments already created keep their own copy of the address.
