# ADR-098 — Multi-Tenant Document Generation — Tenant Templates and Canonical Context Contract

#decision #module/order-mgmt #module/document-gen #integration #status/active

## Status

Active — signed off 2026-06-17. New cross-service integration between TMS and the standalone **document-generator** service (repo `../document-generator`). Generalises the one-off invoice render endpoint from [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] into a tenant-aware document pipeline. Sits under [[ADR-087 — TMS Scope and Non-Goals]] (doc-gen is a sibling service, not a TMS module) and reuses the outbound-boundary discipline of [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]. The doc-gen-side build is specified in the companion handoff `tms-2/docs/handoff/document-generator-multitenant.md`.

## Context

Customers want their printed documents (quotation first, then invoice, delivery note, etc.) to **look different per tenant** and sometimes to **carry different data** — one customer wants subcontractor details on the quotation, another wants a custom image, most want neither.

The `document-generator` service already does the mechanical half: `POST /document_generate` takes `{template, data, ref_no, service_source}`, renders an on-disk Jinja template, converts HTML→PDF via headless Chromium (pyppeteer), uploads to MinIO, returns a URL, and logs the transaction. But:

- **Templates are on-disk and shared** — there is no tenant concept anywhere in doc-gen. One template per doc type for everyone.
- **Logs have no tenant column** — `document_transaction_logs` cannot be scoped or audited per company.
- **Rendering is Jinja** — fine for our own templates, but the moment a customer-supplied HTML is fed through Jinja it becomes a Server-Side Template Injection vector (`{{ config }}`, `{{ ''.__class__.__mro__ }}` → secret/cross-tenant disclosure, RCE).

The operator-facing idea was: a TMS "upload format" box where a customer uploads HTML and tags it `quotation`; at print time doc-gen finds "quotation template for tenant X" and renders it. That shape is correct. This ADR pins down the boundary, the tenancy model, the data contract, and the security decisions so neither side guesses.

**Two distinct problems, kept separate on purpose:**

- **P1 — different look.** Per-tenant template body.
- **P2 — different data.** Some tenants need fields others never use, including data TMS does not natively own.

## Decision

### 1. doc-gen is the single render authority; TMS owns data, tenancy, and the UI

The service boundary stays where it is. doc-gen knows nothing about orders or quotations — it is *"(tenant, doc_type, context) in → PDF URL out."* TMS owns *what a document's data is, who the tenant is, and who may act.* Variable substitution happens **inside doc-gen** (operator decision 2026-06-17): TMS sends raw `context_json`, doc-gen loads the tenant's template and renders. This keeps a single rendering implementation and keeps templating out of TMS.

### 2. Tenant template storage — DB row = truth, body in DB, assets in MinIO (doc-gen side)

doc-gen gains a `document_template` table keyed `(company_id, doc_type, version, is_active)` with the HTML **body stored in the DB column** (templates are KB-sized; the DB gives atomic versioning and a trivial "which is active?" query — MinIO would add a hop and a second consistency domain for no gain). MinIO continues to hold *referenced binary assets* (logos, custom images), which doc-gen already inlines from `/<bucket>/<key>` refs via `inline_image_assets`.

**Default + override:** if a tenant has no active row for a `doc_type`, doc-gen falls back to the system template stored under the sentinel `company_id = 999999` (the existing tenant sentinel, see [[Sentinel group_id]]). Every tenant prints a working document on day one; a custom look is purely an override. Full doc-gen-side spec is in the handoff.

### 3. Logic-less templating — no Jinja on tenant HTML (doc-gen side)

Customer-uploaded templates render through **Mustache (`chevron`), not Jinja** (operator decision 2026-06-17). Mustache is logic-less: `{{var}}` substitution, `{{#section}}…{{/section}}` loops/conditionals, and **no syntax for attribute access or code execution** — it structurally closes the SSTI hole and is friendly for the non-developer editing the HTML. Jinja remains only for doc-gen's own built-in/system templates. doc-gen additionally renders tenant HTML in Chromium with **JavaScript and network/file access disabled** (our documents are static layouts; this blocks SSRF / `file://` reads from hostile markup).

### 4. Canonical superset context per doc_type (TMS side, P1 + most of P2)

TMS builds **one canonical context per `doc_type`** — a `DocumentContextBuilder` service that, given a quotation/invoice/etc. id, assembles *everything TMS knows* about it (order, customer, all lines, subcontractor info, totals, dates) into a flat-ish dict. The template decides what to show. A tenant who wants subcontractor rows references `{{subcontractor.name}}`; one who doesn't omits it. **The data envelope is uniform per doc_type; only the template varies.** This covers "different look" and "different *subset* of standard fields" with zero per-tenant code.

This is a deliberate rejection of per-tenant data pipelines (N tenants × M doc types of bespoke payload code) — that path is unmaintainable and is the trap the original framing risked.

### 5. One typed `extra` bag for genuinely-custom data (TMS side, the rest of P2)

For data TMS does **not** natively own (a custom image, ad-hoc attributes — the "cat picture"), TMS exposes a per-tenant **custom-fields** facility whose values are merged into the context under a single `extra` namespace:

```
context = {
  ...canonical_<doc_type>_superset,   # TMS-owned, identical shape for every tenant
  "extra": { ...tenant custom fields } # the ONLY per-tenant-variable part
}
```

The template references `{{extra.cat_photo}}`. Custom **images** are uploaded to MinIO; TMS puts the `/<bucket>/<key>` ref into `extra`, and doc-gen's existing asset-inliner embeds them. Everything tenant-specific therefore lives in exactly two places — the template and the `extra` bag — never scattered through payload code.

Concretely on the TMS data model: a nullable `custom_fields JSON` column on the relevant aggregate (Quotation / Order / Invoice as each doc_type is added), plus a small admin surface to edit it. v1 may ship a hardcoded `extra` for the first tenant request and generalise to the JSON column as a fast-follow — the contract (`context.extra`) does not change.

### 6. TMS proxies all doc-gen calls; company_id from the JWT, never the client (TMS side, security)

doc-gen has no auth of its own. TMS is the only caller. Every FE action (upload template, list versions, activate, preview, print) hits a **TMS controller** that forwards to doc-gen with `company_id` **derived from the verified JWT (`g`), never from the request body** — the FE cannot assert a tenant id. TMS↔doc-gen is authenticated with a shared key using the existing `CENTER_ACCESS_KEY` pattern. The FE never talks to doc-gen directly.

## API summary

### doc-gen endpoints (built per the handoff; all called only by TMS, all require the shared key + a `company_id` arg)

```
POST   /templates                       upsert a tenant template (company_id, doc_type, html_body) -> new version
GET    /templates?company_id&doc_type   list versions
POST   /templates/<id>/activate         flip is_active within (company_id, doc_type)
POST   /templates/preview               render a body with sample context, return PDF URL (no real data, not persisted as "active")
POST   /document_generate               { company_id, doc_type, ref_no, context }  -> { document_url }   (existing endpoint, now tenant-scoped + Mustache)
```

### TMS endpoints (new, this ADR's build scope)

```
# Template management — proxies; company_id injected from JWT
POST   /documents/templates                    DOCUMENT.edit    -> proxies doc-gen upsert
GET    /documents/templates?doc_type=quotation DOCUMENT.view    -> proxies list
POST   /documents/templates/<id>/activate      DOCUMENT.edit    -> proxies activate
POST   /documents/templates/preview            DOCUMENT.edit    -> proxies preview

# Print — builds canonical context, then calls doc-gen
POST   /documents/<doc_type>/<ref_id>/generate DOCUMENT.view + <doc-type's own view right>
  -> 200 { document_url }
  # server-side: DocumentContextBuilder(doc_type).build(ref_id) -> merge custom_fields as `extra`
  #              -> POST doc-gen /document_generate with company_id from g
```

New permission module `DOCUMENT` (actions view/edit) per [[ADR-074 — Cost and Pricing Permission Modules]] conventions; `edit` governs template upload/activation, `view` governs printing. Printing also requires the underlying document's own view right (e.g. `ORDER.view` for a quotation) so document access never widens data access.

## What this amends / generalises

- **[[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]** — the bespoke invoice render endpoint is the v0 of this pipeline. As `invoice` is onboarded as a `doc_type`, its render path moves onto `DocumentContextBuilder` + tenant templates. ADR-075's economics (COGS, margin) are untouched; only the *presentation/render* hop is generalised. Until migrated, the ADR-075 endpoint keeps working — no big-bang cutover.
- **[[ADR-087 — TMS Scope and Non-Goals]]** — confirms doc-gen is a sibling service TMS integrates with, not a TMS module. This ADR is the integration contract, consistent with that boundary.

## Alternatives considered

- **TMS renders, sends finished HTML to doc-gen.** Rejected (operator, 2026-06-17) — splits templating across two repos and forces TMS to own template storage + a templating engine. doc-gen as sole render authority keeps one implementation.
- **Store template HTML in MinIO.** Rejected — templates are KB-sized; a DB column gives atomic versioning, an easy active-flag query, and transactional consistency. MinIO stays for binary assets, where it earns its keep.
- **Sandboxed Jinja for tenant HTML.** Considered, not chosen — keeps loops/conditionals but leaves a larger attribute-access attack surface to audit forever. Logic-less Mustache removes the class of bug instead of fencing it.
- **Per-tenant data pipelines (bespoke payload per tenant per doc_type).** Rejected — N×M unmaintainable bespoke code. Replaced by canonical superset + single `extra` bag.
- **Throw out doc-gen and rebuild.** Rejected — the valuable parts (Chromium A4/fit-to-one-page PDF, MinIO asset-inlining, download endpoints) already work; a rewrite would mostly re-implement them. This is an evolution, not a rebuild.

## Consequences

- **Good:** Per-tenant look and per-tenant data are both solved, and the variable surface is confined to two well-defined places (template + `extra`).
- **Good:** SSTI/RCE risk from customer HTML is structurally removed (logic-less engine + JS/network-off Chromium), not merely mitigated.
- **Good:** TMS is the single, authenticated caller; tenant id is always server-derived. No new public attack surface.
- **Good:** Default-template fallback (sentinel 999999) means tenants print on day one; custom templates are pure overrides.
- **Tradeoff:** Mustache is logic-less, so any presentation logic (formatting, conditionals beyond simple presence, computed totals) must be pre-computed in `DocumentContextBuilder` and passed in as plain values. This is the right place for it anyway (TMS owns the data) but it grows the context builders.
- **Tradeoff:** Each new `doc_type` is real work on the TMS side — a context builder + (optionally) a custom-fields surface. Quotation first; others onboarded incrementally.
- **Limitation:** v1 may hardcode the first tenant's `extra` before the generic `custom_fields` column lands; the `context.extra` contract is stable across that change.

## Migration / build order

1. **doc-gen** (per handoff): `document_template` table + repo/service; tenant-scoped lookup with 999999 fallback; swap Jinja→`chevron` for tenant bodies; add `company_id` to `document_transaction_logs`; upload/list/activate/preview endpoints; disable JS+network in `html_to_pdf`; shared-key auth.
2. **TMS:** `DOCUMENT` permission module; `DocumentContextBuilder` for `quotation` (superset context); proxy controllers (upload/list/activate/preview) injecting `company_id` from `g`; print endpoint; `custom_fields JSON` column on Quotation (or hardcoded `extra` for the first tenant as a fast-follow).
3. **FE:** "upload format" box (HTML upload + doc_type select + preview), version list/activate, and a "Print" action on the quotation view.
4. Onboard `invoice` next: point ADR-075's render path at `DocumentContextBuilder` once a tenant template exists.

## Related

- `tms-2/docs/handoff/document-generator-multitenant.md` — companion doc-gen-side build spec
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — invoice render endpoint this generalises
- [[ADR-087 — TMS Scope and Non-Goals]] — doc-gen is a sibling service
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — outbound-boundary discipline reused here
- [[ADR-080 — Central Log Identity — service is Project, component is Process]] — doc-gen transaction logging identity
- [[ADR-074 — Cost and Pricing Permission Modules]] — DOCUMENT permission module conventions
- [[Sentinel group_id]] — 999999 sentinel reused for the system/default template
