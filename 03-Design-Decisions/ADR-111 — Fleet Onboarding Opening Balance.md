# ADR-111 — Fleet Onboarding Opening Balance

#decision #module/cost-ledger #module/vehicle-maintenance #module/spare-parts #status/active

## Status

Accepted. Code not started. Defines how an **existing owned fleet** — used vehicles, mid-life tires — is brought onto the platform on migration day: as an **opening-balance snapshot at remaining value + remaining life**, never a replay of history.

Amends [[ADR-004 — Vehicle Purchase Depreciation Spread]] for the onboarding case. Consumes [[ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis]] for the fitted tires.

## Context

- [[ADR-004]] records a vehicle purchase as a **purchase CostEvent** (cash left the account that day) **plus** a **depreciation Cost Rule** over full life from the purchase date.
- On migration day the tenant already owns **used** trucks bought years ago. Feeding original price + original date is wrong: it re-recognizes depreciation the tenant's prior books already took, and fabricates a purchase cash event that never happened on this platform.
- The **fitted tires** are replacement sets bought separately over the vehicle's life; unlike OEM tires their capital is **not** in the vehicle price. But their history is unknown and the tenant rarely tracks per-tire book value — realistically they know brand, serial, and roughly how worn (tread depth / age).
- Standard accounting for a system migration is an **opening balance**: bring each asset in at *carrying value* + *remaining life*; do **not** replay historical transactions.

## Decision

### 1. Onboarding is an opening-balance snapshot, not a backfill

Onboarding creates **no historical CostEvents and no historical trips**. Costs accrue only from **go-live**. This is the governing rule for both the vehicle and its tires. Reconstructing financial history would double-count against whatever the tenant's prior system already recorded and never reconcile.

### 2. Vehicle onboarding — net book value, rule only (amends ADR-004)

A vehicle brought on via **onboarding mode**:

- Creates a **depreciation Cost Rule from net book value over remaining life**:
  `amount = NBV / remaining_life_days`, `effective_from = go-live`, `effective_until = go-live + remaining_life`.
- Creates **NO purchase CostEvent** — no cash left the account on this platform.
- `metadata_` records `mode="onboarding"`, `nbv`, `remaining_life`, and (optional) `original_price` / `original_purchase_date` for reference only.

The **new-purchase path of [[ADR-004]] is unchanged**; onboarding is a distinct `mode` on `setup_purchase`. Leased / sub-contract vehicles are unchanged (lease rule / none, per [[ADR-004]] and [[ADR-029]]).

### 3. Fitted tires via ADR-110 with remaining-life economics

Each fitted tire on an onboarded vehicle is minted through the [[ADR-110]] **vehicle-supplied** path (no GR, no AP, no CostEvent), with:

| Field | Value |
|---|---|
| `current_cycle_max_mileage` | **REMAINING** expected life (from tread depth / age estimate) — **MANDATORY** |
| `current_cycle_cost` | **REMAINING** book value if known, else **0** (default; optional) |
| `current_cycle_km` | 0 (remaining life is expressed in the `max_mileage` budget; km counts forward from go-live) |
| `lifetime_km` | prior km if known, else 0 |

Mandatory `current_cycle_max_mileage` satisfies [[ADR-058]]'s NOT-NULL / `> 0` requirement **and** drives replacement scheduling. Setting it to *remaining* (not full manufacturer) life is consistent with how [[ADR-058]] already treats this field at retread — a **per-cycle remaining-life budget**, not immutable manufacturer life (which stays on `max_mileage`).

Forward per-km cost = `current_cycle_cost ÷ current_cycle_max_mileage` = `remaining_value ÷ remaining_life` → recovers exactly the **unrecovered** portion over the remaining distance. Zero cost ⇒ zero forward charge (the "immaterial then normal" tail until replacement).

### 4. Mandatory vs optional at onboarding

- **MANDATORY:** remaining life per fitted tire. Protects replacement scheduling and satisfies [[ADR-058]]. Closes the classic "new system thinks used tires are fresh → schedules replacement too late" trap.
- **OPTIONAL, default 0/blank:** tire cost basis; vehicle `original_price` / `original_purchase_date` (reference only); `lifetime_km`.

Rationale: forward **scheduling** accuracy depends on remaining life; forward **cost** accuracy is a nice-to-have that degrades gracefully — a mid-life tire charging 0 looks slightly cheap for a few months, then self-corrects at replacement.

### 5. One onboarding widget, three cases

The per-tire onboarding input — **brand, serial, position, remaining-life, optional cost** — is identical whether the tire is:

| Case | remaining-life | cost |
|---|---|---|
| (a) OEM on a **new** truck ([[ADR-110]] §2) | full manufacturer life | 0 |
| (b) used replacement on an **onboarded** truck (this ADR §3) | < full life, from tread/age | remaining value, else 0 |
| (c) separately-bought tire the tenant **can price** | from tread/age | entered |

The cases differ only in what the operator fills in. Case (b) is the default and common one on migration day.

## Consequences

- **Good:** Migration doesn't double-count against the tenant's prior books and doesn't invent cash events. Depreciation and tire cost start clean from go-live.
- **Good:** Replacement scheduling is correct on day one because remaining life is mandatory.
- **Good:** One input widget, three cases; the cost field defaults 0, so a tenant with no book-value data is never blocked.
- **Tradeoff:** Onboarded-vehicle depreciation is only as good as the NBV / remaining-life estimate. Acceptable — it's an estimate either way, and close-and-replace ([[ADR-001 — Close and Replace, Never Mutate]]) allows correction (close the rule, re-run `setup_purchase`).
- **Tradeoff:** Forward tire cost under-recovers when cost is left 0 on a mid-life tire, until replacement. Bounded (one partial cycle) and self-correcting.
- **Tradeoff:** Onboarding is a privileged bulk provisioning action distinct from normal GR / purchase flows. Permission-gated, additive.

## Schema deltas

- **No new tire columns** beyond [[ADR-110]] (`origin`, nullable `source_spare_part_detail_id`).
- `setup_purchase` gains `mode ∈ {new_purchase, onboarding}`; the `onboarding` branch builds the depreciation rule from **NBV + remaining life** and **skips the purchase CostEvent**. `metadata_` carries the onboarding inputs (per the [[ADR-004]] `metadata_` pattern).
- Onboarding provisioning endpoint, e.g. `POST /api/vehicles/<id>/onboarding` carrying vehicle NBV / remaining life + the fitted-tire list (or fold the tire list into the vehicle-create payload). Group-scoped per [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] — onboarding is per-tenant.

## Related

- [[ADR-004 — Vehicle Purchase Depreciation Spread]] — onboarding `mode` added; NBV rule, no purchase event
- [[ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis]] — the vehicle-supplied tire-birth path this consumes
- [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]] — `current_cycle_max_mileage` as per-cycle remaining-life budget
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]] · [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]]
- [[ADR-001 — Close and Replace, Never Mutate]] — editing the depreciation rule
- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] — per-tenant onboarding
- [[Vehicle]] · [[Tire]] · [[Tire Position]]
