# 07 Fleet and dispatch (`FEATURE_FLEET`)

CargoLane's own drivers pick up and deliver shipments around three hubs: **Miami (MIA)**, **Atlanta (ATL)** and
**Dallas (DFW)**. Dispatchers plan daily routes; drivers work through them on their phone.

## Hubs

- **FLT-001** The hub of a pickup is chosen by the first digit of the pickup ZIP code, the hub of a delivery by the
  destination ZIP: 3 → Miami; 0, 1, 2, 4, 5 → Atlanta; 6, 7, 8, 9 → Dallas. International deliveries belong to Miami.

## Vehicles

- **FLT-010** A vehicle has a unit number (two capital letters, a dash and three digits, e.g. `VN-101`, unique), type
  (cargo van, box truck, tractor-trailer), make, model, year (1990 to next year), license plate (1–8 letters, digits or
  dashes), home hub, status (available, maintenance, retired), odometer and next service date.
- **FLT-011** Maximum payload and volume default by type and can be changed (payload 500–80,000 lb):

  | Type | Payload | Volume |
  |---|---|---|
  | Cargo van | 3,500 lb | 400 ft³ |
  | Box truck | 10,000 lb | 1,700 ft³ |
  | Tractor-trailer | 45,000 lb | 3,800 ft³ |

  Screens show payload in the user's units (lb/kg) and volume in ft³ or m³.
- **FLT-012** A vehicle on a dispatched or in-progress route can't be set to maintenance or retired. A vehicle that was
  ever used on a route can't be deleted (retire it instead).

## Drivers

- **FLT-020** A driver profile belongs to a user with the Driver role (one profile per user) and has a license number,
  license class (A or B = commercial driver's license, C = regular), issuing state, expiry date, home hub, status
  (active, on leave, inactive) and hire date.
- **FLT-021** License classes per vehicle: cargo van — any class; box truck — A or B; tractor-trailer — A only.
- **FLT-022** Drivers whose license expires within 30 days are highlighted.

## Routes

- **FLT-030** A route has a code `R-YYYYMMDD-NNN`, a date (today up to 14 days ahead), a hub, a vehicle, a driver,
  notes and a status: Planned → Dispatched → In progress → Completed, or Cancelled.
- **FLT-031** When planning or changing a route: the driver must be active, the driver's license must be valid **on the
  route date** (expiry on or after the route date, API: 422 `LICENSE_EXPIRED`) and match the vehicle (422
  `LICENSE_CLASS_MISMATCH`); the vehicle must be available.
- **FLT-032** A driver and a vehicle can each be on only one route per day (cancelled routes don't count). API: 409
  `DRIVER_ALREADY_BOOKED` / `VEHICLE_ALREADY_BOOKED`.
- **FLT-033** Stops are added while the route is Planned. A **pickup stop** needs a booked shipment with a pickup date on
  the route date; a **delivery stop** needs a shipment at the hub or with a failed delivery attempt. The shipment must
  belong to the route's hub (422 `HUB_MISMATCH`), must not be on hold and can be on only one open stop at a time.
- **FLT-034** Capacity: the total weight of the route's shipments must not exceed the vehicle's payload, and the total
  parcel volume (length × width × height) must not exceed its volume (422 `CAPACITY_EXCEEDED`, the message shows the
  numbers).
- **FLT-035** Driving time: estimated hours of a route = 1 + 0.4 × number of stops. A driver's routes on one day may add
  up to at most **11 hours** (422 `HOURS_EXCEEDED`).
- **FLT-036** The planner shows weight, volume and hours as a percentage of the limits.
- **FLT-037** Pending stops can be reordered while the route is Planned or Dispatched.
- **FLT-038** A route can only be dispatched on its own date (422 `NOT_ROUTE_DATE`) and needs at least one stop.
  Dispatching sets its delivery shipments to "Out for delivery".
- **FLT-039** A route without processed stops can be cancelled with a reason (3–300 characters).
- **FLT-040** The route manifest is a PDF listing the stops in order with tracking numbers, addresses, parcels and
  weights.

## Driver app ("Today's route")

- **DRV-001** Drivers see only their own route for today, with the stops in order, each with the address, tracking
  number, parcel count and weight in the driver's units.
- **DRV-002** Pickup stop: the driver confirms the pickup by entering (scanning) the tracking number; it must match the
  stop's shipment (422 `TRACKING_MISMATCH`). The shipment becomes Picked up. If the pickup can't happen the driver
  records a reason (not ready, business closed, no one available); the shipment stays booked.
- **DRV-003** Delivery stop: "Delivered" needs the name of the person who received it; "Couldn't deliver" needs a reason
  (SHP-032). The shipment rules of document 03 apply, including return to sender after 3 failed attempts.
- **DRV-004** The first processed stop moves the route to In progress; when no pending stops are left the route is
  Completed.
- **DRV-005** A stop can be processed only once (409). Stops of other drivers can't be seen or changed (404).
- **DRV-006** Shipments on an open route are not moved by the carrier network simulator (TST-030).
