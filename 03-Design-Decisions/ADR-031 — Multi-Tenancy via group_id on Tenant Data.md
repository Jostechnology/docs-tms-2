# ADR-031 — Multi-Tenancy via group_id on Tenant Data

#decision #status/superseded

## Status

Superseded. Multi-tenancy has been dropped. The platform operates as a single-tenant system. `group_id` columns are not required.

## Context

Original design assumed the platform would host multiple operating companies on one deployment and required tenant isolation via a `group_id` column on every tenant-data table.

## Decision

**Reversed. Single-tenant architecture only. No `group_id` column on any table.**

All tables that previously carried `group_id` under this ADR no longer require it. No service-layer `group_id` filtering. No denormalisation of tenant identifiers.

## Consequences

- **Good:** Simpler schema — one fewer column and index per table.
- **Good:** No service-layer filtering boilerplate.
- **Good:** No risk of cross-tenant data leaks or `group_id` consistency bugs.
- **Tradeoff:** Introducing multi-tenancy later would require retrofitting every tenant-data table.

## Related

- [[Value Conventions]]
- [[Customer]] · [[Order]] · [[Work Order]] · [[Vehicle]] · [[Driver]]
