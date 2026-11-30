# 05 Tracking and notifications (`FEATURE_TRACKING`)

## Public tracking page

- **TRK-001** Anyone can track shipments at `http://localhost:3000/track` without signing in. Signed-in users find the
  page under "Track a package".
- **TRK-002** Up to **10** tracking numbers can be entered at once, separated by commas, semicolons or new lines. Duplicates
  are ignored. Spaces inside a number and lower-case letters are accepted (`cl 1000001097` = `CL1000001097`).
- **TRK-003** A number with the wrong format or a wrong check digit (SHP-002) shows "That doesn't look like a CargoLane
  tracking number" (API: 400 `INVALID_TRACKING_NUMBER`). An unknown number, or a shipment that is still a draft, shows
  "not found" (API: 404).
- **TRK-004** The result shows the status, a progress bar (Booked → Picked up → In transit → Out for delivery →
  Delivered), service, origin city/state/country, destination city/state/postal code/country, pickup date, estimated
  delivery date, number of parcels, total weight (lb and kg), and the tracking history with the newest event first. For
  delivered shipments it shows the delivery time and who signed for it.
- **TRK-005** Privacy: the public page and API never show street addresses, phone numbers, email addresses, contact
  names, prices, references or the customer's name. Internal notes and reasons (for example the reason for a hold or a
  cancellation) are replaced by neutral texts such as "Shipment on hold. Contact the shipper for details."
- **TRK-006** Public tracking is limited to **30 requests per minute** per IP address across all public tracking
  requests. Above that the page shows "Too many requests" (API: 429 `RATE_LIMITED` with a `Retry-After` header in
  seconds).

## Email updates for a tracking number

- **TRK-010** On the result page anyone can subscribe an email address to updates for that shipment. Subscribing the
  same address twice keeps one subscription. A shipment can have at most **5** subscribers (API: 422
  `SUBSCRIPTION_LIMIT`).
- **TRK-011** Delivered, returned and cancelled shipments can't be subscribed to (API: 422 `SUBSCRIPTION_NOT_ALLOWED`).
- **TRK-012** A confirmation email is sent with an unsubscribe link. Opening the link stops the updates.

## Shipment update emails

- **NTF-001** Emails are sent when a shipment is booked, picked up, out for delivery, delivered, has a failed delivery
  attempt, is put on hold, is returned to the sender or is cancelled. No emails are sent for "in transit" or "at hub".
- **NTF-002** Recipients:
  - users of the shipping customer who have "Email me when my shipments change status" switched on (PRF-001);
  - the recipient's email address on the shipment, only for "out for delivery" and "delivered";
  - subscribers (TRK-010).

  A person receives one email per status change even when they belong to more than one group.
- **NTF-003** Each email has a status-specific subject and text, the tracking number, the estimated delivery date as
  `MM/DD/YYYY`, the last location and a link to the public tracking page. Failed attempts include the reason;
  deliveries include who signed.
- **NTF-004** Dispatchers and administrators can see which emails were sent for a shipment (API:
  `GET /api/shipments/{id}/notifications`).
