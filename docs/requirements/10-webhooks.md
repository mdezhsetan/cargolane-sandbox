# 10 Webhooks (`FEATURE_WEBHOOKS`)

Webhooks let a customer's own systems receive events from CargoLane, for example to update an online shop when a
parcel is delivered.

## Endpoints

- **WHK-001** Customer users manage their company's webhook endpoints; administrators can see and manage all.
- **WHK-002** An endpoint has a URL (http or https, max 500 characters, no user name or password in the URL), an
  optional description (max 120), one or more event types, an active flag and a secret. A customer can have at most
  **5** endpoints.
- **WHK-003** Event types: `shipment.status_changed` (every status change), `shipment.delivered`, `shipment.exception`
  (delivery failed, on hold, returned to sender), `invoice.issued`, `invoice.paid`.
- **WHK-004** The secret looks like `whsec_` followed by 32 characters. It is hidden by default, can be revealed and
  copied, and can be replaced ("rotate secret"); the old secret stops working immediately.
- **WHK-005** "Send test event" sends a `ping` event to the endpoint right away (also to a paused endpoint).

## Deliveries

- **WHK-010** Each event is sent as an HTTP POST with a JSON body
  `{"id": "evt_…", "type": "shipment.delivered", "createdAt": "…", "data": {…}}` and the headers
  `Content-Type: application/json`, `User-Agent: CargoLane-Webhooks/1.0`, `X-CargoLane-Event`, `X-CargoLane-Event-Id`,
  `X-CargoLane-Delivery` and `X-CargoLane-Signature`.
- **WHK-011** Signature: `X-CargoLane-Signature: t=<unix time in seconds>,v1=<signature>` where the signature is the
  lowercase hex HMAC-SHA256 of the text `<t>.<raw request body>` using the endpoint's secret as key. Receivers can
  recalculate it to check that the request came from CargoLane.
- **WHK-012** Shipment events contain shipmentId, trackingNumber, status, previousStatus, location, description,
  occurredAt, estimatedDelivery and reference. Invoice events contain invoiceId, invoiceNumber, status, total,
  amountPaid, balanceDue, currency, issueDate and dueDate.
- **WHK-013** A delivery succeeds when the receiver answers with a 2xx status within 5 seconds.
- **WHK-014** Failed deliveries are retried after **10 s, 30 s and 90 s** (4 attempts in total), then marked Failed.
  Receivers answering with 4xx (except 408 and 429) are not retried: the delivery fails immediately.
- **WHK-015** All attempts of an event use the same event id, so receivers can ignore duplicates.
- **WHK-016** The endpoint page lists deliveries (newest first, filter by status) with event type, status, number of
  attempts, last HTTP status and time. A delivery's details show the payload, every attempt and the receiver's response
  (first 500 characters).
- **WHK-017** Finished deliveries (succeeded or failed) can be redelivered. A redelivery is a new delivery with the
  same event id and payload and its own retries.
- **WHK-018** Paused endpoints receive no events; pending retries to an endpoint that is paused are marked Failed.
