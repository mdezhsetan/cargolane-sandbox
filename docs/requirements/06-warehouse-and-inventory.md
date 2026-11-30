# 06 Warehouse and inventory (`FEATURE_WAREHOUSE`)

CargoLane stores and ships products for its customers (third-party logistics) from three warehouses: Miami (MIA),
Atlanta (ATL) and Dallas (DFW).

## Warehouses and bins

- **WHS-001** A warehouse has a code (3 capital letters, unique), name, US address, phone and active flag.
- **WHS-002** Bin locations have a code `A-01-03` (aisle letter, rack, shelf), unique within the warehouse, a type
  (pick, bulk, receiving, quarantine) and an active flag. A bin that holds stock can't be deactivated
  (409 `BIN_NOT_EMPTY`). Inactive bins and warehouses can't receive stock.

## Products

- **WHS-010** A product (SKU) belongs to a customer and has a SKU (3–20 capital letters, digits or dashes, unique, entered
  in any case and stored in capitals, cannot be changed), name (2–120), optional description (max 500), unit weight
  (> 0, max 150 lb, entered in the user's units), optional dimensions, unit value in USD and a low-stock threshold
  (0–100,000 units).
- **WHS-011** Inactive products can't be received, picked or transferred; only adjustments are allowed.

## Stock and movements

- **WHS-020** Stock is kept per product and bin in whole units and can **never be negative**.
- **WHS-021** Every stock change is a movement with a number `MV-######`, recorded in an unchangeable ledger with the
  user, time, quantity and the resulting balance:
  - **Receipt**: into a bin, 1–10,000 units, optional reference (PO number, max 40).
  - **Pick**: out of a bin, 1–10,000 units and no more than the bin holds, optional reference (order number).
  - **Transfer**: from one bin to a different bin, also between warehouses; no more than the source bin holds.
  - **Adjustment**: a positive or negative correction in one bin with a reason (damaged, lost, found, count correction,
    expired) and a note (3–300 characters). The result can't be below zero.
- **WHS-022** Taking more than is available is refused with 422 `INSUFFICIENT_STOCK` and a message stating the
  available quantity, for every movement type.
- **WHS-023** The ledger can be filtered by product, warehouse, type and date range and exported to CSV (max 5,000
  rows).

## Low stock

- **WHS-030** A product is low in a warehouse when the warehouse's total on hand is **below** its threshold (equal to the
  threshold is not low).
- **WHS-031** When **any** movement (receipt, pick, transfer or adjustment) brings a warehouse total below the threshold,
  one low-stock alert is opened and all active warehouse clerks and administrators get the email "Low stock: <SKU> at
  <warehouse>". No second alert or email is sent while the alert is open.
- **WHS-032** The alert closes automatically when the total is back at or above the threshold. Changing a product's
  threshold or active flag re-checks its alerts immediately. The `low-stock-scan` job (daily at 6:00 AM ET or on demand)
  re-checks everything.

## Cycle counts

- **WHS-040** A cycle count (`CC-####`) is started for a warehouse, optionally limited to one aisle, and can be "blind".
  It lists every product and bin with stock in scope and records the expected quantity at that moment. Only one open
  or submitted count can cover the same area of a warehouse (409 `COUNT_IN_PROGRESS`).
- **WHS-041** Counters enter the counted quantity per line (whole number ≥ 0) and can add a line for a product found in a
  bin where none was expected (expected 0).
- **WHS-042** In a blind count, warehouse clerks don't see expected quantities or variances until the count is approved;
  administrators always see them.
- **WHS-043** A count can be submitted when every line is counted (422 `COUNT_INCOMPLETE` otherwise), and approved by an
  administrator. Open or submitted counts can be cancelled.
- **WHS-044** Variance = counted − expected; variance % = variance ÷ expected × 100, rounded to 1 decimal (not shown
  when expected is 0); variance value = variance × unit value. The variance report can be downloaded as CSV.
- **WHS-045** Approval creates "count correction" adjustments for every line with a variance, applied to the bin's
  current stock. If that would make stock negative, approval is refused (409 `NEGATIVE_STOCK`).

## Access

- **WHS-050** Administrators and warehouse clerks manage everything above; dispatchers can read inventory, products and
  alerts. Customer users see "My inventory": only their own products, stock and movements (read-only).
