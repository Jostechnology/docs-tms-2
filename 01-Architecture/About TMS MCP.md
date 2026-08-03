---
tags: [tms, mcp, ai, architecture]
created: 2026-07-06
source-repo: Desktop/jos/tms-mcp
---

# About TMS MCP

**TMS MCP** is a hosted [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server that exposes the TMS API as Claude tools. It lets anyone in the company talk to the TMS from claude.ai in natural language (English or Thai) — pricing a lane, checking fleet availability, validating an import spreadsheet — with every call running as the logged-in TMS user.

- **Repo:** `Desktop/jos/tms-mcp` (Python, FastMCP, uvicorn/Starlette, Docker)
- **Transport:** Streamable HTTP on `:8005/mcp`, reached from claude.ai through an ngrok tunnel
- **Related:** [[ADR-109 Import Data Validation Flow]]

## Architecture

```
claude.ai connector ──HTTPS──> ngrok ──:8005/mcp──> tms-mcp container ──user's TMS JWT──> TMS backend
                     (OAuth login → per-user token, mapped server-side)
```

One service, one port, one tunnel. The MCP server is also a small **OAuth 2.0 Authorization + Resource Server** that delegates login to TMS:

- Claude discovers `/.well-known/oauth-authorization-server`, registers dynamically, and sends the user to a login page that authenticates against TMS (`POST /api/login`).
- The server mints **opaque access/refresh tokens** and maps them server-side to the user's real TMS JWTs. Every tool call therefore runs with that user's company and permissions (ADR-108: MCP session scoping).
- No dev-token fallback: no login → 401. `TMS_USE_STUB=true` exists for tokenless local dev with fake data.
- Token store is currently **in-memory** — single container only; a restart logs everyone out. Redis is the planned fix.
- Login is rate-limited per real client IP and per username, because proxied logins all reach TMS from the server's IP.

## Tool catalog

| Group | Tools | What for |
|---|---|---|
| Entity lookup | `find_entity` | Resolve names → IDs (customer, location, vehicle, vehicle type, driver) |
| Pricing | `estimate_trip_cost`, `quote_lane`, `price_for_target_margin`, `compare_scenarios` | Lane cost, selling price at target margin, in-house vs subcontract |
| Executive | `business_dashboard`, `fleet_health`, `cost_per_km`, `margin_by_customer`, `flag_anomalies` | KPI snapshots and anomaly surfacing for management |
| Fleet planner | `fleet_availability`, `suggest_vehicle_for_order`, `check_load_fit`, `work_order_status`, `start_gate_check` | Which trucks/drivers are free, what fits, trip status, why a work order can/can't start |
| Order intake | `create_order`, `list_customer_locations`, `search_products` | Create orders conversationally |
| Import check | `list_import_types`, `get_import_spec`, `verify_import_file`, `validate_data`, `apply_fixes`, `preview_import`, `get_file` | Validate/fix import spreadsheets **without the file ever entering the model context** — see [[ADR-109 Import Data Validation Flow]] |
| Reports | `list_report_definitions`, `preview_report`, `create_report_run`, `get_report_run` | Run and fetch TMS report definitions |

The import flow deserves its own note: files are uploaded **out of band** (browser → upload endpoint on our domain), referenced by an opaque token, validated by a deterministic rule engine, then gated by the TMS dry-run preview. The final commit into TMS stays human-only. Full design and security model in [[ADR-109 Import Data Validation Flow]].

## Operational notes

- `docker compose up --build`, then `ngrok http 8005`; connector URL is the ngrok HTTPS URL + `/mcp`.
- Health probes: `/healthz`, `/health`, `/health_check`.
- A background sweep (hourly, started via a lifespan wrap) purges expired import staging files.
- Server instructions push the model to **never ask for a chat attachment** for imports — the upload link is the only file channel. Thai trigger phrases are handled explicitly since end users mostly write in Thai.

## Known gaps (as of 2026-07-06)

- OAuth token store and import blob store are in-memory → single instance, wiped on restart.
- Import staging needs a real blob store (S3/Redis) with signed download URLs.
- `reformat_date` fix op is a stub; `unique_in_file` rule not implemented.
- TMS preview endpoint contract for `preview_import` still to be confirmed.
