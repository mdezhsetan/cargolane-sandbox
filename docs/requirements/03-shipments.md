# 03 Shipments

A shipment moves one or more parcels from a US pickup address to a destination address with one service level.

## Tracking numbers

- **SHP-001** Every shipment gets a unique tracking number when it is created: `CL` followed by 10 digits, for example
  `CL1000001097`. The first 9 digits are a serial number, the last digit is a check digit.
- **SHP-002** Check digit: multiply the 9 serial digits by the weights 8, 6, 4, 2, 3, 5, 9, 7, 1, add the results, take
  the remainder of dividing by 11 and subtract it from 11. A result of 10 becomes 0 and a result of 11 becomes 5.
  Example: serial `100000109` → 1×8 + 0 + 0 + 0 + 0 + 0 + 1×9 + 0×7 + 9×1 = 26 → 26 mod 11 = 4 → 11 − 4 = 7 →
  `CL1000001097`.

## Who can do what

| Action | Customer (own shipments) | Dispatcher, Admin | Finance, Warehouse clerk |
|---|---|---|---|
| View and search shipments, print labels, export | yes | yes | yes |
| Create, edit draft, book, delete draft, cancel | yes | yes | no |
| Record scans, put on hold, release hold | no | yes | no |

Drivers work only through their route (document 07).

## Creating a shipment

- **SHP-010** Staff choose the customer first; customer users always ship for their own company.
- **SHP-011** The pickup address must be in the US. The pickup and delivery addresses can be picked from the
  customer's address book or entered (rules in document 02). Choosing an address from another customer's address
  book is refused ("was not found in the customer's address book").
- **SHP-012** A shipment has 1 to **20** parcels. For each parcel: weight (> 0, max 3 decimals), length, width and
  height (> 0, max 1 decimal), declared value (USD 0 to 5,000, max 2 decimals, default 0) and optional contents
  (max 120 characters). Values are entered in the user's units; the units can be switched per shipment.
- **SHP-013** Parcel limits: weight max **150 lb (68 kg)**; longest side max **108 in (274 cm)**; length + girth
  (longest side + 2 × the other two sides) max **165 in (419 cm)**.
- **SHP-014** The service must be available for the route (document 04, RAT-010). Hazardous materials cannot be shipped
  internationally or with Same-Day.
- **SHP-015** Pickup date rules: not in the past, not on a Sunday, not on a carrier holiday, at most 30 days ahead.
  Saturday pickups are allowed. A pickup for today must be requested before **5:00 PM ET**. When no date is given, the
  next possible pickup day is used. Same-Day rules: see RAT-012.
- **SHP-016** Optional: reference (max 40 characters, e.g. a PO number), notes for the driver (max 1000) and a discount
  code (document 04).
- **SHP-017** The web app creates a shipment in three steps: Addresses → Parcels and service → Review and book. "Back"
  keeps everything already entered. Moving to the review step saves the shipment as a **draft** and shows its price.
- **SHP-018** All validation errors of the shipment are shown together, next to the fields.

## Drafts and booking

- **SHP-020** A draft has a tracking number and a price but is not scheduled for pickup. Drafts can be edited (the
  price is recalculated), deleted or booked. Labels are not available for drafts.
- **SHP-021** Booking re-checks the pickup date and recalculates the price at current rates (unless the shipment was
  created from a quote that is still valid; see document 04). The discount code's usage is counted at booking.
- **SHP-022** Booking is refused for suspended customers (CUS-008) and when the credit limit would be exceeded
  (CRD-002).
- **SHP-023** A booked shipment shows "Shipment booked" with the scheduled pickup date in its tracking history.

## Status flow

```
DRAFT ──book──▶ BOOKED ──▶ PICKED_UP ──▶ IN_TRANSIT ──▶ AT_HUB ──▶ OUT_FOR_DELIVERY ──▶ DELIVERED
  │               │                          ▲            │  │            │
  │               │                          └────────────┘  │            ▼
  └──cancel──▶ CANCELLED ◀──cancel──┘                        │      DELIVERY_FAILED ──▶ OUT_FOR_DELIVERY (retry)
                                                             │            │
                                     ON_HOLD (from any active status,     └─ 3rd failure ──▶ RETURNED_TO_SENDER
                                     released back to the previous one)
```

| From | Allowed scans |
|---|---|
| BOOKED | PICKED_UP |
| PICKED_UP | IN_TRANSIT |
| IN_TRANSIT | AT_HUB |
| AT_HUB | IN_TRANSIT (to the next hub), OUT_FOR_DELIVERY |
| OUT_FOR_DELIVERY | DELIVERED, DELIVERY_FAILED |
| DELIVERY_FAILED | OUT_FOR_DELIVERY |

- **SHP-030** Any other status change is refused (API: 409 `INVALID_TRANSITION`, the message lists the allowed
  statuses).
- **SHP-031** DELIVERED requires the name of the person who received the parcel (2–80 characters). The delivery time
  and recipient are shown on the shipment.
- **SHP-032** DELIVERY_FAILED requires a reason: no one available, address not found, refused by recipient, access
  restricted or business closed. Each failure counts as a delivery attempt.
- **SHP-033** After the **3rd** failed delivery attempt the shipment automatically becomes RETURNED_TO_SENDER.
- **SHP-034** Cancelling is possible only for DRAFT and BOOKED shipments (before pickup) and requires a reason (3–300
  characters). Otherwise: 409 `INVALID_STATE`.
- **SHP-035** Dispatchers and administrators can put an active shipment on hold with a reason (3–300 characters) and
  release it later; it then returns to the status it had before the hold. Drafts, held shipments and finished
  shipments (DELIVERED, RETURNED_TO_SENDER, CANCELLED) cannot be put on hold.
- **SHP-036** Every status change adds an entry to the tracking history with time, location and description. Default
  locations: pickup city for PICKED_UP, the origin hub for IN_TRANSIT, the destination hub for AT_HUB and the
  destination city afterwards. Staff can enter a different location and a note (max 200 characters).
- **SHP-037** Hubs: Newark NJ (ZIPs starting 0 or 1), Atlanta GA (2 and 4), Miami FL (3 and all international),
  Chicago IL (5 and 6), Dallas TX (7 and 8), Los Angeles CA (9).
- **SHP-038** If two people change the same shipment at the same time, the second change is refused (API: 409
  `CONCURRENT_MODIFICATION`).

## Estimated delivery

- **SHP-040** Estimated delivery = pickup date + the service's transit time in business days (document 04,
  RAT-011). Same-Day is delivered on the pickup date.

## Shipment list

- **SHP-050** Search by tracking number, reference, recipient name, recipient company or destination city (not
  case-sensitive, partial matches).
- **SHP-051** Filter by one or more statuses, service, customer (staff only) and creation date range (inclusive, ET).
  Filters are kept in the page URL so a filtered list can be bookmarked.
- **SHP-052** Sort by tracking number, status, reference, pickup date, estimated delivery, total or creation date.
  Default: newest first.
- **SHP-053** "Export CSV" downloads the shipments matching the current filters (max 5,000 rows) with columns
  `tracking_number, status, service, customer, reference, origin, recipient, destination, country, parcels,
  weight_lb, pickup_date, estimated_delivery, total_usd, created_at`. Values containing commas or quotes are quoted
  according to RFC 4180.

## Shipping label

- **SHP-060** Booked and later shipments have a 4 × 6 inch PDF label with one page per parcel showing the service,
  sender, recipient, parcel "n of m", weight, ship date, zone, reference, hazmat/residential flags and a Code 128
  barcode of the tracking number.

## CSV import

- **IMP-001** Customers, dispatchers and administrators can create up to **200** shipments from a `.csv` file (max 2 MB).
  Staff choose the customer. A template can be downloaded.
- **IMP-002** Columns: `reference, service, pickup_date, recipient_name, company, address_line1, address_line2, city,
  region, postal_code, country, phone, email, residential, weight, length, width, height, declared_value,
  description`. Required columns: `service, recipient_name, address_line1, city, country, phone, weight, length,
  width, height`. Column names are not case-sensitive. A file missing a required column is rejected as a whole.
- **IMP-003** Each row is one shipment with one parcel, picked up from the customer's **default pickup address** (an
  import without a default pickup address is refused). Weights and dimensions are in the importing user's units.
  `pickup_date` accepts `MM/DD/YYYY` or `YYYY-MM-DD`; `residential` accepts true/false, yes/no, y/n, 1/0.
- **IMP-004** Valid rows are created even when other rows fail. The result lists every row with its line number in the
  file (the header is line 1), the tracking number or the problems; problem field names are the CSV column names.
- **IMP-005** "Check file" validates without creating anything. By default shipments are created as drafts; the "Book
  right away" option books them.
- **IMP-006** Values containing commas must be quoted (`"200 Biscayne Blvd, Suite 4"`) and are imported correctly.
