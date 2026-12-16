# Variant — Chokesurinya

New customer line branched off SAAS (base). Current working line (`chokesurinya-dev`).

#variant #scope/chokesurinya-only
Index: [[Variants — Index]]

## Branches

`chokesurinya-dev` (and `chokesurinya-*`). FE redesign work on `chokesurinya-fe-redesign` (off `chokesurinya-dev`).

## What this variant is

Chokesurinya is a **human-transport** operator (MIXED: scheduled staff/employee shuttles **and** charter/for-hire passenger trips). It is a pivot of the freight/logistics TMS: the **backend cores are UNCHANGED** — ledger, route service, quotation, order, work-order all stay. The change is **frontend only**: wording (freight→human transport Thai), tone, a few flow trims, and hiding cargo-specific functions.

> [!warning] Backend scope opened 2026-11-25. The "frontend only" scope above held until the driver-model work. [[ADR-169 — Directly-Payable Subcontract and Individual Drivers via Pay-Routed Work Order Legs]] adds a **base** backend capability (unified `m_driver` + `driver_type` + `pay_route`) that Chokesurinya is the first line to switch on. See §Backend deltas.

> Design authority for this variant = this doc. The FE design spec below was approved by the operator 2026-11-22 (Order-Create mockup approved).

## Deltas from base (FE human-transport redesign)

### Decisions (LOCKED 2026-11-22)

1. **Passenger count + per-head pricing: YES.** Repurpose the `weight_kg` stop column `น้ำหนัก (กก.)` → **`จำนวนผู้โดยสาร (คน)`**. Repurpose the `per_weight` pricing method → **`per_pax`** (`ราคา/คน`), reusing the same numeric field — FE relabel only, **NO backend change**. **Hide** `volume_m3` (`ปริมาตร`) everywhere.
2. **Stop wording: NEUTRAL** `จุดรับ` / `จุดส่ง` everywhere (not รับสินค้า/ส่งสินค้า, not passenger-explicit variants).
3. **Order type split: NOT NOW.** Keep the existing `เหมาคัน` (dedicated_vehicle) flag only; no staff-vs-charter badge/segmented control. Possible future Order-setting.
4. **Maintenance + Spare Parts: KEEP.** `ใบรับสินค้า`/GRN/tires/PM stay (operator services its own fleet).
5. **Seat/capacity field: DEFER** (net-new backend field).
6. **`งานวิ่งประจำ`: KEEP** label; `เที่ยวประจำ` optional tooltip.

### Build architecture

- **Central glossary module** (`src/app/variant/glossary.ts` or similar): every human-transport term lives in one place. Relabeling imports from it; no re-hardcoding. (Current FE hardcodes Thai inline — `react-intl` present but used in 1 file only; `สินค้า` in 64+ files.)
- **`features.cargo` flag** (`src/app/variant/features.ts`): one switch hides Products/Packages/Containers/LoadFit/load-scan across Order + WorkOrder. Chokesurinya = `cargo:false`; saas-dev = `cargo:true`.

### A. Glossary — freight → human transport (Thai the operator reads; code/enum names unchanged)

| Current Thai | Code/English concept | Human-transport Thai |
|---|---|---|
| รับสินค้า | stop_type `pickup` | **จุดรับ** |
| ส่งสินค้า | stop_type `drop` | **จุดส่ง** |
| สินค้า (goods mode / product) | product order mode / goods | **(remove mode)**; where it's the thing carried → **ผู้โดยสาร** |
| น้ำหนัก (กก.) | `weight_kg` | **จำนวนผู้โดยสาร (คน)** (repurpose) |
| ปริมาตร (ลบ.ม.) | `volume_m3` | **(hide)** |
| ราคา/กก. · per_weight | pricing `per_weight`/`rate_per_kg` | **ราคา/คน** (`per_pax`, repurpose) |
| ราคา/จุด · per_stop | pricing `per_stop` | **ราคา/จุด** (keep) |
| งานขนส่ง | WorkOrder (menu `WORK`) | **งานเดินรถ / งานรับ-ส่ง** |
| ต้นทุนการขนส่ง | WORK_ORDER_COST | **ต้นทุนการเดินรถ** |
| ติดตามการจัดส่ง | ControlTower / tracking | **ติดตามการเดินรถ** |
| สถานะการจัดส่ง | DeliveryStatus report | **สถานะการรับ-ส่ง** |
| เหมาคัน / ค่าเที่ยวเหมา / เที่ยว / เช่าเหมา | dedicated_vehicle / charter | **KEEP** — already correct human-transport terms |
| ใบรับสินค้า | GoodsReceipt (**spare parts**) | **KEEP** — parts-into-warehouse for maintenance, NOT customer cargo |
| พัสดุ / ภาชนะหมุนเวียน / ตรวจการจัดวางสินค้า | Packages / Containers / LoadFit | **(hide whole features)** |
| รายการสินค้า / หน่วยสินค้า | PRODUCT nav module | **(hide nav module)** |

### B. Hide list (feature-flag OFF, not delete) — `features.cargo`

- **Nav modules/subs** (`AuthMenu.tsx`): `PRODUCT` (+ PRODUCT_LIST, UNIT), `PACKAGE`, `RETURNABLE_CONTAINER`, product-margin pricing tab. (Already permission-gated via `SidebarMenuMain.tsx`.)
- **In-screen:** Orders product/สินค้า mode (`CreateOrderPage.tsx:863,2044-2064`), `CreateProductOrderForm.tsx`, all `ProductsSection`, OrderDetail product/package/container panels + self-pickup block, WorkOrder load-scan + LoadFit + product-line POD gate, `per_weight` pricing (→ relabel to per_pax, not hide), container modals.
- Wrap embedded Order/WorkOrder cargo panels in one `features.cargo` check.

### C. Per-screen map (restructure MINIMALLY; relabel aggressively)

- **Order-Create** (biggest change, **mockup approved**): remove `สินค้า|ขนส่ง` mode toggle, default to transport, drop `CreateProductOrderForm` branch; title → `สร้างงานรับ-ส่ง`, subtitle `ลูกค้า · เที่ยว · นโยบาย`; neutral `จุดรับ/จุดส่ง`; `จำนวนผู้โดยสาร (คน)` column; drop volume/products; pricing seg `เหมาคัน · ราคา/จุด · ราคา/คน · ตารางราคา`. 3-step spine + rate cards + ad-hoc stops + instant-WO STAY.
- **Order-Detail / WorkOrder-Detail:** STAY; trim cargo panels + relabel stops + headcount.
- **Quotation:** minimal — eligible stop-type labels only; hide `per_weight` offer.
- **Nav/Sidebar:** relabels per glossary; hide cargo modules; icons truck/box → bus/person.
- **Service (`งานวิ่งประจำ`):** staff-shuttle spine; relabel stop labels. **Landmine:** `ServiceType.ts STOP_TYPE_LABEL` is shared but CreateOrderPage/WorkOrderDetail **hardcode pickup/drop inline** — fixing the map alone is NOT enough.
- **ControlTower / DeliveryStatus report:** relabel จัดส่ง→เดินรถ/รับ-ส่ง.

### D. Visual tone (level 2 — evolution, keep Metronic DNA)

Keep Metronic shell/grid/cards/colors. Swap signifier icons (truck/box → `bi bi-bus-front` / person / seat), people-moving empty-state copy. No bespoke freight art found to replace.

### Full working spec

Authored 2026-11-22 (scratchpad, ephemeral): `chokesurinya-design-spec.md` — content captured above. This doc is the durable source.

### Build status (FE, branch `chokesurinya-fe-redesign`)

**Wave 1 SHIPPED** (commits on branch, `tsc --noEmit` clean):
- Foundation: `src/app/variant/glossary.ts` (order/stop/pricing/workOrder/tracking/doc/icon namespaces) + `features.ts` (`cargo:false`).
- Order-Create (mode toggle removed, passenger column, pricing relabel) — `6a03917`.
- Slices 2–5 (`abae17e`, 23 files): Nav & shell (AuthMenu route-config filter hides PRODUCT/PRODUCT_LIST/UNIT/PACKAGE/RETURNABLE_CONTAINER + product-margin; งานขนส่ง→งานเดินรถ); Order/WO read side (OrderDetail, WorkOrderDetail, CompleteStopModal + 6 WO modals, Step3RoutesSummary); Customer docs & tracking (InvoiceRenderView goods-section hidden, documentStarterTemplates goods blocks dropped, TrackingPage/DeliveryStatus/ControlTowerLive จัดส่ง→เดินรถ/รับ-ส่ง); Quotation/Service/Customer/planner (ServiceType.STOP_TYPE_LABEL shared-map fix, Customer location headings, planner service-time labels).
- Reachability: no ungated in-app links into hidden cargo screens. Residual: direct-URL to `/product` etc. still renders (routes not gated — no visible path).

### E. Remaining surfaces (wave 2)

**Wave 2 user-visible SHIPPED** (`2f22aef`, tsc clean): charge-type labels (ค่าขึ้น/ลงสินค้า → TERMS.charge.loading/unloading = ค่าขึ้นรถ/ค่าลงรถ, both enum files in sync); CostVisibilityType supplier → ผู้ขาย; Supplier Detail+List → ผู้ขายอะไหล่ + product-catalog tab hidden behind FEATURES.cargo; CreateCustomerInvoiceModal goods-expand gated; ProductPL hidden from Reports list; ReportPickers placeholder. **`TERMS.charge.loading/unloading` wording ('ค่าขึ้นรถ'/'ค่าลงรถ') is provisional — confirm the human-transport term on visual review.**

**Deferred (low-priority admin, NOT done):** `VehicleSettingPanel` (fuel-calibration test-weight สินค้า), `DocumentTemplateSetting` (template-preview sample data = freight example). **Residual (hidden, direct-URL only, not relabeled):** `ProductMarginPage.tsx` + `ProductPL.tsx` internals still read สินค้า — unreachable via nav/list when cargo off, consistent with hide-not-delete.

### Original grep tail (for reference)

| Group | Files | Recommended disposition |
|---|---|---|
| Charge-type labels (ค่าขึ้น/ลงสินค้า — forbidden verbs, shown in pricing) | `AccessorialChargeType.ts`, `SurchargeRule.ts` (keep the two in sync per [[project_fe_two_chargetype_enums]]) | **Relabel** → ค่าขึ้นรถ/ค่าลงรถ (or neutral) |
| Cost-visibility enum labels | `CostVisibilityType.ts` (ผู้ขายสินค้า, จัดสรรสินค้า, ต้นทุนสินค้า) | Relabel ผู้ขายสินค้า→ผู้ขาย; sourcing/product-cost appear only with cargo |
| Supplier module | `SupplierDetail/List`, supplier modals (ผู้ขายสินค้า + product catalog) | Relabel title→ซัพพลายเออร์; **keep** catalog (spare-parts vendors) — needs confirm |
| Billing invoice modal | `CreateCustomerInvoiceModal.tsx` (goods column, customer-facing) | Relabel/hide goods column |
| Reports | `ProductPL` (cargo→hide), `FuelInventoryReport`, `SparePartReport`, `ReportPickers` | ProductPL hide; others relabel |
| Low-priority admin | `VehicleSettingPanel` (fuel-calibration test weight), `DocumentTemplateSetting` (sample preview data) | Relabel สินค้า→neutral load / passenger example; defer-able |

## Backend deltas (ADR-169 — directly-payable drivers)

First backend divergence from the FE-only scope, and it lands on **base** (not a chokesurinya-only fork) — see [[ADR-169 — Directly-Payable Subcontract and Individual Drivers via Pay-Routed Work Order Legs]]. Chokesurinya's requirement drives it; other lines inherit the dormant capability.

- **Policy ON here:** `driver_direct_pay_default = true`. Subcontract and individual drivers are paid **directly per driver** via [[Driver Payout]] (`pay_route = DIRECT`), not bundled into the partner's [[Subcontractor Bill]]. A direct leg bills the partner nothing (whole-leg rule — operator confirmed).
- **Subcontract employees + individual ("ghost") drivers** are `m_driver` rows with `driver_type = subcontract | individual`; the ad-hoc `external_*` plate/driver hatch stays for true one-offs.
- Base lines (saas-dev etc.) keep `driver_direct_pay_default = false` → identical money behaviour to [[ADR-163 — Subcontractor Resource Master and Declared Execution]].

### Cost Centers (ADR-182) — FIRST chokesurinya-only backend divergence

[[ADR-182 — Customer Cost Centers (Chokesurinya)]] adds a per-customer managed list (`m_cost_center`) and an optional `m_order_line.cost_center_id` tag. Unlike ADR-169, this does **NOT** land on base — the table, column, migration, endpoints, `revenue_by_cost_center` report and FE live only on `chokesurinya-*`.

- **Phase 1 (building 2026-12-16):** master + customer-page CRUD + per-order-line picker + bespoke `revenue_by_cost_center` report. UI label: "Cost Center" (literal English; no Thai translation).
- **Deferred (doc-only):** invoice split per cost center; no Cost Ledger / Cost Event wiring.
- Isolation = the branch itself (no runtime flag); the column is simply absent from other lines' schema.

## Database & migrations

- `#pending` DB name for this line — confirm with `flask db current`. (BE merged saas-dev 2026-11-22: 3 new migrations — `spare_part_photo`, `a172sparepartwac`, `seed_delivery_summary_report` — run `flask db upgrade`.)

## Do-not-port list (keep OUT of saas-dev)

- Human-transport **relabel** (glossary), `features.cargo=false`, Order-Create mode-toggle removal, weight→passenger / per_weight→per_pax repurpose. saas-dev stays cargo (`features.cargo=true`), freight wording.
- **Not** the [[ADR-169 — Directly-Payable Subcontract and Individual Drivers via Pay-Routed Work Order Legs]] driver-model change — that is **base** and ports to saas-dev. Only the `driver_direct_pay_default = true` *setting value* is chokesurinya-specific; the columns, fold migration, and code go to base.
- **Customer Cost Centers ([[ADR-182 — Customer Cost Centers (Chokesurinya)]]) — keep OUT entirely.** `m_cost_center` table, `m_order_line.cost_center_id` column + migration, `cost_center_*` repo/service/controller, `revenue_by_cost_center` report, and all FE (customer-page CRUD, order-line picker, report component). Chokesurinya-only; do not cherry-pick to saas-dev/iso/thaimui.

## Open questions for the operator

- Per-passenger pricing granularity confirmed (per_pax yes). Seat/capacity = deferred (net-new BE). Staff-vs-charter order-type badge = future Order-setting.
