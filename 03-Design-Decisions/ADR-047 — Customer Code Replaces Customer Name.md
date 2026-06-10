# ADR-047 — Customer Code Replaces Customer Name

#decision #module/order-mgmt #status/active

## Status

Accepted — 2026-05-06

## Context

[[Customer]] previously held two textual identifiers:

- `name` — short display name (`String(150)`, non-unique)
- `legal_name` — full legal entity name for invoicing (`String(200)`, non-unique)

In practice the two fields collapsed into the same role. `name` was being filled with the same value as `legal_name` (or with a shortened variant), and there was no stable short identifier for cross-system lookup, integration keys, or operator shorthand.

Operators wanted a stable, short, unique business code (e.g. `ACME001`, `BIGCO`) to use in tickets, integrations, and screens. Two free-text "name" fields with no uniqueness guaranteed neither.

## Decision

### Rule 1 — Replace `name` with `customer_code`

`Customer.name` is renamed to `Customer.customer_code`. The column is `String(50)`, `NOT NULL`, `UNIQUE`. No format constraint beyond length — operators choose their own convention.

### Rule 2 — `legal_name` becomes the canonical display

Anywhere the system previously rendered `customer.name` for human display, it now renders `legal_name`. `customer_code` is for lookup, search, and short-form references.

### Rule 3 — Search filters search both

Endpoints that previously filtered `Customer.name` (customer list, order list, quotation list, service list) now match against `customer_code` *and* `legal_name`.

## Consequences

- Migration `f9a0b1c2d3e4` renames the column and adds the unique index. Existing values flow through unchanged. Data already populated with non-code-shaped values (e.g. full names) remain valid; cleanup is operator-driven.
- API: request and response payloads use `customer_code` instead of `name`. Clients must update.
- The `CustomerLocationWithCustomerSchema` nested customer payload exposes `{customer_id, customer_code}`.

## Related

- [[Customer]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
