# 04 Rates and quotes

The rating engine prices every shipment. The **Rates** module (`FEATURE_RATES`) adds the quote calculator, saved
quotes, the pricing reference pages and discount-code management.

## Zones

Zones describe distance. They are based on the first 3 digits of the ZIP codes (the "ZIP prefix").

- **RAT-001** Zone 9: the pickup or the destination is in Alaska (ZIP prefixes 995–999), Hawaii (967–968) or Puerto
  Rico (006–009).
- **RAT-002** Zone 2: pickup and destination have the same ZIP prefix.
- **RAT-003** Zone 3: different ZIP prefix but the same first digit.
- **RAT-004** Otherwise: zone = 4 + the difference between the two regions in the table below, with a maximum of 8.

  | First ZIP digit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
  |---|---|---|---|---|---|---|---|---|---|---|
  | Region | 0 | 0 | 1 | 1 | 2 | 3 | 3 | 4 | 5 | 6 |

  Example: Miami 33122 (region 1) to New York 10001 (region 0) → 4 + 1 = Zone 5. Miami to Seattle 98101 (region 6)
  → 4 + 5 = 9 → capped at Zone 8.
- **RAT-005** International zones: Canada, Mexico and Caribbean (Jamaica).

## Services

- **RAT-010** Service availability:

  | Service | Available for |
  |---|---|
  | Ground, 3-Day Select | Zones 2–8 |
  | 2nd Day Air, Next Day Air | Zones 2–9 |
  | Same-Day (Miami metro) | Pickup **and** destination ZIP prefix 330, 331 or 332 |
  | International Standard, International Express | Canada, Mexico, Caribbean |

- **RAT-011** Transit time in business days after pickup:

  | Service | Transit time |
  |---|---|
  | Ground | Zone 2: 1, Zone 3: 2, Zones 4–5: 3, Zones 6–7: 4, Zone 8: 5 |
  | 3-Day Select | 3 |
  | 2nd Day Air | 2 (Zone 9: 3) |
  | Next Day Air | 1 (Zone 9: 2) |
  | Same-Day | delivered the same day |
  | International Standard | Canada 5, Mexico 6, Caribbean 7 |
  | International Express | Canada 2, Mexico 3, Caribbean 3 |

- **RAT-012** Same-Day shipments are picked up today, must be booked before **12:00 PM ET** and are only available
  Monday to Friday, excluding carrier holidays.
- **RAT-013** Hazardous materials are not accepted for Same-Day and international services.

## Billable weight

- **RAT-020** Dimensional weight = length × width × height in inches ÷ **139** (metric input is converted to inches
  first). Billable weight of a parcel = the greater of actual weight and dimensional weight, **rounded up to the next
  whole pound** (minimum 1 lb). The shipment's billable weight is the sum of its parcels.
- **RAT-021** Large package: length + girth above **130 in** → large package surcharge per parcel and a minimum
  billable weight of **90 lb** for that parcel.
- **RAT-022** Additional handling (per parcel, not combined with large package): longest side above **48 in**, or
  second-longest side above **30 in**, or actual weight above **50 lb**.

## Charges

- **RAT-023** Transport charge per parcel = price for the first pound + price per additional pound × (billable weight
  − 1). Prices in USD (first lb + each additional lb):

| Service | Zone 2 | Zone 3 | Zone 4 | Zone 5 | Zone 6 | Zone 7 | Zone 8 | Zone 9 |
|---|---|---|---|---|---|---|---|---|
| Ground | 10.20 + 0.55 | 11.05 + 0.67 | 11.90 + 0.79 | 12.75 + 0.91 | 13.60 + 1.03 | 14.45 + 1.15 | 15.30 + 1.27 | not offered |
| 3-Day Select | 17.50 + 1.10 | 19.60 + 1.30 | 21.70 + 1.50 | 23.80 + 1.70 | 25.90 + 1.90 | 28.00 + 2.10 | 30.10 + 2.30 | not offered |
| 2nd Day Air | 24.40 + 1.85 | 27.60 + 2.15 | 30.80 + 2.45 | 34.00 + 2.75 | 37.20 + 3.05 | 40.40 + 3.35 | 43.60 + 3.65 | 68.00 + 4.90 |
| Next Day Air | 42.00 + 3.10 | 47.50 + 3.55 | 53.00 + 4.00 | 58.50 + 4.45 | 64.00 + 4.90 | 69.50 + 5.35 | 75.00 + 5.80 | 98.00 + 6.75 |

| Service | Same-Day (Miami metro) | Canada | Mexico | Caribbean |
|---|---|---|---|---|
| Same-Day | 89.00 + 1.50 | — | — | — |
| International Standard | — | 38.50 + 2.80 | 44.00 + 3.20 | 52.00 + 3.90 |
| International Express | — | 72.00 + 5.10 | 81.00 + 5.60 | 94.00 + 6.40 |

- **RAT-024** Shipment surcharges (domestic shipments only unless stated):

  | Surcharge | Amount (default) | When |
  |---|---|---|
  | Residential delivery | USD 5.15 per shipment | Destination is residential (domestic only) |
  | Extended area | USD 4.50 per shipment | Destination ZIP prefix 596, 693, 797, 832, 883 or 898 |
  | Remote area | USD 14.00 per shipment | Destination ZIP prefix 967, 968, 995–999 |
  | Additional handling | USD 18.50 per parcel | RAT-022 |
  | Large package | USD 95.00 per parcel | RAT-021 |
  | Hazardous materials | USD 45.00 per shipment | Hazmat flag set |

- **RAT-025** Fuel surcharge = **14.5%** (default) of transport + additional handling + large package charges.
- **RAT-026** Declared value coverage per parcel: the first USD 100 is free; above that USD **1.05 per USD 100 or part
  of it**, with a minimum of USD **3.50**. Example: declared value USD 500 → 4 × 1.05 = USD 4.20; USD 150 → minimum
  USD 3.50.
- **RAT-027** Every amount is rounded to the cent. The price breakdown lists each parcel's transport charge, each
  surcharge, fuel, coverage, discount and tax.

## Discount codes

- **RAT-030** Codes are not case-sensitive. A code must exist and be active, today must be between its "valid from" and
  "valid until" dates (both inclusive), and its usage limit must not be reached. Messages: "is not a valid discount
  code", "is not valid yet", "has expired", "has reached its usage limit".
- **RAT-031** A percentage discount applies to transport + surcharges + fuel (not to coverage). A fixed discount
  can't be more than that amount.
- **RAT-032** A code's usage is counted when a shipment using it is **booked** (not when quoting or saving a draft).

## Sales tax

- **RAT-040** Sales tax depends on the **destination state**. International shipments are not taxed.
- **RAT-041** Taxable amount = transport + surcharges + fuel − discount. Declared value coverage is never taxable.
- **RAT-042** Tax = taxable amount × the state rate, rounded once to the cent. No tax when the state has no sales tax,
  when shipping charges are not taxable in that state, or when the customer has a valid exemption certificate for that
  state (TAX-002).
- **RAT-043** The price explains the tax decision, for example "Texas sales tax 6.25% on shipping charges (coverage is
  not taxable)", "Shipping charges are not taxable in Florida", "No state sales tax in OR", "Tax exempt in GA
  (certificate …)", "International shipments are not subject to US sales tax".
- **RAT-044** State tax table (state rates only; local taxes are not charged):

| State | Rate | Shipping taxable | State | Rate | Shipping taxable |
|---|---|---|---|---|---|
| Alabama (AL) | 4% | no | Montana (MT) | 0% | no |
| Alaska (AK) | 0% | no | Nebraska (NE) | 5.5% | yes |
| Arizona (AZ) | 5.6% | no | Nevada (NV) | 6.85% | no |
| Arkansas (AR) | 6.5% | yes | New Hampshire (NH) | 0% | no |
| California (CA) | 7.25% | no | New Jersey (NJ) | 6.625% | yes |
| Colorado (CO) | 2.9% | no | New Mexico (NM) | 4.875% | yes |
| Connecticut (CT) | 6.35% | yes | New York (NY) | 4% | yes |
| Delaware (DE) | 0% | no | North Carolina (NC) | 4.75% | yes |
| District of Columbia (DC) | 6% | yes | North Dakota (ND) | 5% | yes |
| Florida (FL) | 6% | no | Ohio (OH) | 5.75% | yes |
| Georgia (GA) | 4% | yes | Oklahoma (OK) | 4.5% | no |
| Hawaii (HI) | 4% | yes | Oregon (OR) | 0% | no |
| Idaho (ID) | 6% | no | Pennsylvania (PA) | 6% | yes |
| Illinois (IL) | 6.25% | no | Puerto Rico (PR) | 10.5% | yes |
| Indiana (IN) | 7% | yes | Rhode Island (RI) | 7% | yes |
| Iowa (IA) | 6% | no | South Carolina (SC) | 6% | yes |
| Kansas (KS) | 6.5% | yes | South Dakota (SD) | 4.2% | yes |
| Kentucky (KY) | 6% | yes | Tennessee (TN) | 7% | yes |
| Louisiana (LA) | 4.45% | no | Texas (TX) | 6.25% | yes |
| Maine (ME) | 5.5% | no | Utah (UT) | 4.85% | no |
| Maryland (MD) | 6% | no | Vermont (VT) | 6% | yes |
| Massachusetts (MA) | 6.25% | no | Virginia (VA) | 5.3% | no |
| Michigan (MI) | 6% | yes | Washington (WA) | 6.5% | yes |
| Minnesota (MN) | 6.875% | yes | West Virginia (WV) | 6% | yes |
| Mississippi (MS) | 7% | yes | Wisconsin (WI) | 5% | yes |
| Missouri (MO) | 4.225% | no | Wyoming (WY) | 4% | no |


- **RAT-045** Total = transport + surcharges + fuel + coverage − discount + tax.

## Quote calculator and saved quotes (Rates module)

- **QTE-001** Customers, dispatchers, finance users and administrators can price a shipment: pickup ZIP and state,
  destination country, region and postal code, residential flag, parcels, pickup date, hazmat flag and discount code.
  Staff can choose a customer so that the customer's tax exemption applies.
- **QTE-002** "Compare services" shows all seven services with their total and estimated delivery date, or the reason a
  service is not available for this shipment.
- **QTE-003** A quote is saved with a number `Q-######` for a customer. It guarantees the price until **11:59 PM ET on
  the 7th day** after the day it was created (setting "quote validity days"). Statuses: Valid, Expired, Used.
- **QTE-004** A valid quote can be turned into a shipment once. The pickup ZIP and state and the destination country,
  region, postal code and residential flag must match the quote (API: 422 `QUOTE_MISMATCH`). The quoted price is
  kept even if prices changed since.
- **QTE-005** Using an expired quote is refused (422 `QUOTE_EXPIRED`); using a quote a second time is refused (409
  `QUOTE_ALREADY_USED`). Quotes saved without a customer cannot be turned into shipments.
- **QTE-006** Editing a draft created from a quote re-prices it at current rates and frees the quote. Deleting or
  cancelling such a draft frees the quote too. Booking such a draft after the quote expired is refused until the draft
  is edited (re-priced).
- **QTE-007** Customers only see their own quotes.

## Pricing administration (Rates module)

- **PRC-001** Administrators, finance users and dispatchers can view the fees and settings, the rate card, the sales-tax
  table and the area surcharge list. Only administrators can change settings; changes are written to the audit log
  and apply to new prices only (saved quotes keep their price).
- **PRC-002** Setting limits: fuel surcharge 0–50%; fees USD 0–1,000; quote validity 1–30 whole days; at most 2
  decimals.
- **PRC-003** Administrators and finance users manage discount codes: code (4–20 letters or digits, unique, stored in
  capitals, cannot be changed later), description, type (percentage up to 50% or fixed amount up to USD 500), valid
  from/until (until not before from), optional usage limit (at least 1) and active flag. The list shows the status:
  Active, Paused, Scheduled, Expired or Used up.
