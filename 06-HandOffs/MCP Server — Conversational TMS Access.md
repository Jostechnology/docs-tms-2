# Handoff — MCP Server (Conversational TMS Access)

**Owner:** (TBD)
**Reviewer:** jao
**Status:** Not started
**Created:** 2026-06-29
**Spec:** (none yet — this handoff is the brief; an ADR should follow)
**Repo you work in:** new repo / service `tms-mcp` (NOT the TMS backend repo, but it calls it)

---

## 0. Read this first — you don't know TMS, that's fine

This document assumes **no prior knowledge** of the TMS (Transport Management System) or of MCP. Sections 1–3 are background; the actual build starts at section 4. Read top to bottom once, then use section 6 (tool catalog) as your working reference.

You will **not** be writing transport/logistics business logic. The TMS backend already does all of it. Your job is to build a **thin translation layer** that lets an AI assistant (Claude) call the TMS in plain language. If you find yourself computing a price or a route yourself, stop — that logic already exists behind an HTTP endpoint and you should be calling it.

---

## 1. What the TMS is (the 2-minute version)

The TMS is a backend that runs a **trucking / logistics company**. The core chain of objects:

- A **[[Customer]]** asks the company to move goods.
- Sales makes a **[[Quotation]]** (a price for a lane/route).
- An accepted quote becomes an **[[Order]]** (a committed job: pick up here, drop off there, this cargo).
- Planning turns orders into **[[Work Order]]s** — the actual trip: which **[[Vehicle]]** (truck), which **[[Driver]]**, in what route/sequence of **[[Work Order Stop]]s**.
- As the trip runs, the system tracks **cost** (fuel, driver pay, maintenance, tolls) as **[[Cost Event]]s**, and bills the customer.

So the spine is: **Quotation → Order → Work Order → Trip executed → Cost & Revenue recorded.**

Two cost primitives you'll hear about: **[[Cost Rule]]** (an ongoing obligation, e.g. monthly insurance) and **[[Cost Event]]** (a one-time spend, e.g. one fuel fill). Everything financial flows into those. You don't need to manipulate them — but reports you expose read from them.

That's enough. If you want depth, the design vault entry point is `00-Systems/Home.md`, and the central data model is [[Model — Order to Work Order Chain]].

### One critical fact: the TMS is multi-tenant
Multiple transport companies use the same backend. Every request is scoped to one company (tenant) via the logged-in user's token. **You must never let one tenant see another's data.** Good news: the TMS enforces this itself as long as you call it with the right user token (see §5). You do not implement tenancy — you just must not bypass it.

---

## 2. What MCP is (the 2-minute version)

**MCP = Model Context Protocol.** It's a standard way to give an AI assistant a set of **tools** it can call. Think of it as "plugins for Claude."

- You run an **MCP server** that exposes named tools, e.g. `quote_lane`, `fleet_availability`.
- An **MCP client** (Claude Desktop, Claude Code, or claude.ai) connects to your server, sees the tool list, and calls a tool when the user's request needs it.
- A tool call is: client sends `{tool_name, arguments}` → your server runs code → returns a result (JSON/text) → Claude reads it and answers the user.

So when a user types *"quote me Bangkok to Chonburi, 20 tons,"* Claude decides to call your `quote_lane` tool with those arguments, your tool calls the TMS, and Claude turns the JSON answer into a sentence.

**You are building the server and its tools.** Each tool is a small function: parse arguments → call a TMS HTTP endpoint with the user's token → return the response.

### Transports (how client and server talk)
Two ways an MCP client connects. You'll use both, at different stages:
- **stdio** — the client launches your server as a local subprocess and talks over stdin/stdout. No network, no URL. Easiest; use for local dev and Claude Desktop testing.
- **HTTP (streamable HTTP / SSE)** — your server is a web service at a URL. Needed when the client is *not* on the same machine (claude.ai web, remote users). Use later, for deploy.

---

## 3. Who this is for (the target users)

We are optimizing for **three roles**. Build tools that answer *their* questions, in their words.

| Role | What they do all day | What they'll ask the assistant |
| --- | --- | --- |
| **Fleet Planner** | Turn orders into routed, vehicle+driver-assigned trips; react when trucks break down | *"Plan tomorrow's routes." "What truck fits this 18m³ order?" "Which trucks are free Thursday?" "Why can't WO-1042 start?"* |
| **Fleet Sales** | Price lanes fast, win deals at acceptable margin | *"Quote Bangkok→Chonburi, 20 ton." "What price gives me 15% margin?" "In-house vs subcontract for this lane?" "What's this customer's history?"* |
| **LSP Executive** | Watch business health, spot bleeding, decide | *"How did we do last week?" "Which customer has the worst margin?" "Anything off in the fleet this week?"* |

(LSP = Logistics Service Provider — i.e. the transport company itself.)

The design principle: **expose intents a human would actually voice, not database tables.** Nobody says "update OrderLocation.volume_m3" to an assistant. They say "quote this lane." Build the second kind.

---

## 4. Architecture — the one decision that matters

**Your MCP server is just another client of the existing TMS API.** It sits beside the TMS web frontend and the mobile app as a peer caller.

```mermaid
flowchart TD
    Claude["Claude (MCP client)<br/>user types: 'quote Bangkok to Chonburi, 20 ton'"]
    MCP["tms-mcp  ⟵ YOU BUILD THIS<br/>thin translation layer · zero business logic"]
    API["TMS backend (already exists)<br/>enforces auth · tenancy · business rules · returns DTO"]
    DB[("MySQL")]

    Claude -->|"tool call: quote_lane{from, to, weight}"| MCP
    MCP -->|"HTTP POST /api/pricing/quote  + user JWT"| API
    API --> DB
    API -->|"price DTO (JSON)"| MCP
    MCP -->|"raw JSON back to Claude"| Claude
    Claude -.->|"Claude narrates the answer"| User["Fleet Sales user"]
```

### Why this shape — and two things NOT to do

**❌ Do not give the agent a database connection.** An LLM writing SQL has no permission checks, no tenant scoping, no audit trail, no business rules. One bad query leaks another company's orders. Hard no. All access goes through the TMS API.

**❌ Do not create one tool per TMS endpoint.** The TMS has hundreds of endpoints, mostly CRUD plumbing. Exposing all of them floods Claude's context, makes it pick wrong, and is slow and expensive. Instead, hand-pick **~15–25 task-shaped tools** (section 6), each mapping to a real human intent. One tool may call several endpoints internally — that's correct.

**✅ Do wrap the TMS over HTTP with the user's token.** The MCP server holds **zero business logic**. It is a *translator*: natural-language-shaped tool in → existing authenticated endpoint → DTO out. Auth, tenancy, permissions, and rules are all enforced by the TMS you already trust.

> **Boundary rule:** `tms-mcp` knows nothing about how prices or routes are computed. It is *"(intent, arguments, user token) in → TMS response out."* Do not reimplement TMS logic. Do not read the TMS database directly. If an intent has no endpoint yet, that's the *only* case where a small new endpoint gets added **on the TMS side** (by the TMS team), not logic added in the MCP server.

---

## 5. Auth & tenancy — how to call the TMS safely

The TMS authenticates every request with a **JWT** (a signed token) in `Authorization: Bearer <token>`. The token carries the user's identity and their **company_id** (tenant). The TMS uses it to (a) check the user is allowed to do the action via a **permission tree** (`MODULE.action` strings like `PRICING.view`), and (b) auto-scope all data to that company. You get tenancy and authorization *for free* as long as every tool call forwards a valid user token.

**For local development (now):** don't build per-user login. Put one **dev JWT** in an env var (`TMS_DEV_TOKEN`) and have every tool send it. This logs you in as one test user at one test company. Enough to build and test all tools.

**For real/remote use (deploy time, later):** each end user must supply their own token so their own permissions and company apply. That's a deploy-time concern — see §8. **Do not solve it now**; it will distract from getting the tools right.

**Never** hardcode a token that isn't a throwaway dev token, and never log tokens.

---

## 5A. Auth model — who holds the token (the part everyone trips on)

The word "agent" is overloaded. There are **three** actors, and the token does **not** live where you'd guess:

| Actor | What it is | Holds the token? |
|---|---|---|
| **The model** | Claude the LLM — writes text, decides which tool to call | **No.** Only ever sees tool schemas + results. |
| **The MCP client** | the Claude app (Desktop / claude.ai / ChatGPT) | Remote/OAuth mode: **yes** (the session token). |
| **The MCP server** (`tms-mcp`) | your process | Local mode: **yes** (JWT in env). |

**The model never sees, sends, or knows a token.** Identity is not something the model figures out — it's baked **inside** the JWT, and the **TMS** extracts `user_id` + `company_id` from it. Whoever's token is attached *is* the user.

### Trace: user says "give me order 5" (Phase 1)

```mermaid
sequenceDiagram
    participant LLM as Model (LLM)
    participant M as tms-mcp (server)
    participant T as TMS

    LLM->>M: get_order{ id: 5 }   %% no token — just the id
    Note over M: token lives HERE (env: TMS_DEV_TOKEN)
    M->>T: GET /api/orders/5  +  Authorization: Bearer <JWT>
    Note over T: decodes JWT → user_id + company_id<br/>checks permission · scopes to company
    T-->>M: order 5 JSON (or 404 if it's another company's)
    M-->>LLM: JSON  →  model narrates
```

The model passes **IDs**; the server passes **tokens**; the TMS turns the token into **identity**. The model is never in the auth path.

### Now vs later

| Mode | Who holds it | What you build | When |
|---|---|---|---|
| **Local (stdio)** | MCP server env — one JWT (token "B") | nothing — paste a JWT | **Phase 1 / now** |
| **Remote (multi-user)** | the client app, via OAuth (token "A") → server maps A→TMS JWT (B) | **server-side OAuth 2.1** + token→identity mapping | deploy stage, later |

- **Local:** one token, the TMS JWT, in env. No "token A", no mapping. The server forwards that exact JWT.
- **Remote:** the client (Claude web / ChatGPT) does an OAuth login and **holds token A**; your server receives A and exchanges it for (or maps it to) the TMS **JWT (B)**. You implement the **server side** of the MCP auth standard *once* — any compliant client then handles holding the token for free.

> **Decision: defer OAuth.** For now — and even a first single-user deployed demo — use the env JWT. Build OAuth only when **multiple real users with different permissions** show up. Two notes for a deployed demo on the env approach: the JWT **expires** (10h access / 7d refresh — re-mint it), and the TMS already has a non-expiring **`CENTER_ACCESS_KEY`** service-key path in `@verify_required` — fine for a single shared identity, but it gives *everyone the same permissions*, so the moment you need per-user authz, that's your signal to build real OAuth.

---

## 6. The tool catalog — what to build

Group tools by persona. Each entry: tool name, what the user says, and the TMS capability it wraps. **Build read-only tools first** (90% of the value, zero risk). The TMS team will point you at the exact endpoint per tool — most already exist.

### Shared (build this FIRST — everything depends on it)
- **`find_entity`** — resolve a fuzzy human name to an ID. *"the Chonburi customer," "truck 70-1234," "yesterday's order to Big C."* Inputs: `kind` (customer/vehicle/order/location/driver), `query` (free text). Returns ranked matches `{id, label, hint}`. **Why first:** every other tool takes IDs internally but users speak names. Without this, the whole MCP feels broken. One resolver fixes all tools at once.

### Fleet Sales (recommended starting slice)
- **`estimate_trip_cost`** — internal cost of running a lane with a vehicle type. Grounds every quote in real cost-per-km. *(wraps the trip cost estimator service)*
- **`quote_lane`** — suggested customer price for a lane + cargo. *"Quote Bangkok→Chonburi, 1 trailer, 20 ton."* *(wraps the Pricing Console / suggested-price engine)*
- **`price_for_target_margin`** — inverse calc. *"What price gives me 15%?"*
- **`compare_scenarios`** — in-house vs subcontract, or vehicle A vs B, side by side. *(wraps scenario compare)*
- **`customer_history`** — past orders, revenue, margin for one customer. *(wraps the revenue-by-customer report)*
- *(write, later)* **`commit_spot_order`** — turn an accepted quote into a real Order. **Guarded** — needs create permission.

### Fleet Planner
- **`fleet_availability`** — which trucks/drivers are free on a date. *"Which trucks are idle Thursday?"* *(wraps the Fleet Calendar)*
- **`suggest_vehicle_for_order`** — which vehicle type/size fits an order. *(wraps typed-slot + load-fit logic)*
- **`check_load_fit`** — does this cargo fit this vehicle, and at what utilization. *(wraps the load-fit / bin-pack connector)*
- **`work_order_status`** — status + ETA of a trip. *"Where's WO-1042, is it late?"* *(wraps control-tower / live-fleet read)*
- **`start_gate_check`** — why a work order can or can't start (readiness/packages). *"Why can't WO-1042 start?"*
- *(write, later)* **`plan_routes`** — run the route optimizer over a day's orders. **Heavy + guarded** — kicks the VRP solver; returns a draft, doesn't auto-commit.
- *(write, later)* **`reassign_stop`** — move a stop from one truck to another. **Guarded.**

### LSP Executive
- **`business_dashboard`** — revenue, P&L, fleet cost-per-km vs target, one shot. *"How did we do last week?"* *(wraps the main dashboard fan-out)*
- **`fleet_health`** — utilization, maintenance, safety widgets. *(wraps the maintenance/fleet dashboard)*
- **`cost_per_km`** — CPK per vehicle or vehicle type, with outliers. *(wraps compute-on-read CPK)*
- **`margin_by_customer`** — customers ranked by margin. *"Who's my worst account?"*
- **`flag_anomalies`** — *"anything off this week?"* → late trips, margin dips, overdue maintenance, CPK outliers. **Most MCP-native exec tool** — the thing no single dashboard screen answers today. May need a small new TMS endpoint that aggregates; flag to the TMS team if so.

### Output rule for every tool
Return **structured data (the TMS DTO), not pre-written prose.** Let Claude narrate. Don't format tables or write sentences in the tool — you'll fight the model. Just pass the JSON through (optionally trimmed to the fields that matter).

---

## 6A. First Phase build sheet — Fleet Sales

This is the concrete first deliverable. **Goal:** a Fleet Sales user can talk a quote into existence. Five read-only tools, nothing that writes to the DB. Here's exactly what to build on each side.

### Components you build in `tms-mcp` (the new repo)

| Component | What it is | Notes |
|---|---|---|
| **Server bootstrap** | The MCP server process + **stdio** transport | One file. Registers the tools, starts listening. |
| **TMS HTTP client** | Tiny wrapper that calls the TMS API with the JWT | Reads `TMS_BASE_URL` + `TMS_DEV_TOKEN` from env. Every tool goes through it. |
| **`find_entity` tool** | Resolve a fuzzy name → ID (customer, location) | **Build first** — the other tools need IDs. |
| **`estimate_trip_cost` tool** | Internal cost of a lane for a vehicle type | Grounds price in real cost-per-km. |
| **`quote_lane` tool** | Suggested customer price for lane + cargo | The headline tool. |
| **`price_for_target_margin` tool** | Inverse: price that yields a target margin | |
| **`compare_scenarios` tool** | In-house vs subcontract (or vehicle A vs B) | |
| **Config** | `.env` with base URL + dev token | No per-user auth this phase. |

Each tool = an input schema (what args Claude must pass) + a mapper (args → which TMS endpoint) + return the JSON. That's it.

### Components on the TMS side (mostly already exist)

| Component | Status | Action |
|---|---|---|
| Pricing / suggested-price endpoint | **exists** (Pricing Console, [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards|ADR-085]]/095) | `quote_lane` wraps it. |
| Trip cost estimate endpoint | **exists** (`trip_cost_service`) | `estimate_trip_cost` wraps it. |
| Scenario compare endpoint | **exists** ([[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver|ADR-096]]) | `compare_scenarios` wraps it. |
| Customer/location name-search | **partial** — location search shipped (ADR-095); customer search may be missing | **Verify; add a small `GET /api/.../search?q=` if absent.** This is the one likely TMS-side build. |
| `price_for_target_margin` | **verify** — inverse calc may not be a single endpoint | If absent, add a thin endpoint or compute in the tool from the quote+cost endpoints. |
| Dev user + permissions | **needs setup** | A test user whose permission tree includes `PRICING.view` (+ whatever the wrapped endpoints check), and its JWT used as `TMS_DEV_TOKEN`. |

> **Rule of thumb:** if a tool needs data the TMS doesn't already expose, that's the *only* time you add code on the TMS side — and it's a small read endpoint, never business logic in the MCP server.

### What one real conversation looks like end-to-end

```mermaid
sequenceDiagram
    participant U as Sales user
    participant C as Claude
    participant M as tms-mcp
    participant T as TMS API

    U->>C: "Big C wants BKK→Chonburi, 20t, asking 5% off — still 15% margin?"
    C->>M: find_entity{kind: customer, query: "Big C"}
    M->>T: GET /customers/search?q=Big C  (+JWT)
    T-->>M: [{id: 42, label: "Big C Logistics"}]
    M-->>C: customer 42
    C->>M: quote_lane{customer: 42, from: BKK, to: Chonburi, weight: 20t}
    M->>T: POST /api/pricing/quote  (+JWT)
    T-->>M: {price, cost, margin: 0.18}
    M-->>C: quote DTO
    C->>M: price_for_target_margin{...same..., target: 0.15}
    M->>T: (quote/cost endpoint)
    T-->>M: {floor_price}
    M-->>C: floor price DTO
    C-->>U: "List 12,400฿. At −5% you're still ~13.5% — floor for 15% is 11,900฿."
```

### Definition of done for Phase 1
- The five tools run green in the **MCP Inspector** against a local TMS (`localhost:5000`).
- Added to **Claude Desktop** (stdio), and the conversation above works in plain language.
- No write tools, no deploy, no per-user auth yet.

---

## 7. How to test — no deploy needed

Test **local-first**. You do not deploy anything to develop this.

**Step 1 — Test tools with no MCP and no Claude at all.**
Each tool is just a function that calls the TMS. Unit-test it directly: call `quote_lane(...)` against the TMS running at `http://localhost:5000` with your dev token, assert the response. This catches ~90% of bugs before any AI is involved.

**Step 2 — Use the MCP Inspector (your main harness).**
```
npx @modelcontextprotocol/inspector
```
A local web UI that connects to your MCP server, lists your tools, and lets you fire each one with arguments and see the raw result — exactly what Claude would see. No Claude account needed. Live here while building.

**Step 3 — Wire into Claude Desktop over stdio (real feel).**
Add your server to `claude_desktop_config.json` (command + args + env with the dev token), restart Claude Desktop, and have a real conversation: *"quote me Bangkok to Chonburi, 20 ton."* Everything still localhost — TMS on `:5000`, MCP server spawned locally, nothing exposed to the internet.

**Step 4 — ngrok / deploy: only when remote, later.**
You need a public URL **only** when a client that isn't on your machine must reach the server (claude.ai web, a teammate, multi-user). For a quick demo to claude.ai, `ngrok http <port>` to tunnel your local HTTP server is the right throwaway answer. Real multi-user production → deploy the server properly next to the TMS API with per-user JWTs (§8). **Ignore this entire step until the tools are good.**

---

## 8. Phasing — do it in this order

1. **Scaffold + `find_entity` + 1 read tool** (`quote_lane`), stdio, dev token, driven by the Inspector. Prove the whole loop end to end.
2. **Finish the Fleet Sales read slice** (`estimate_trip_cost`, `price_for_target_margin`, `compare_scenarios`, `customer_history`). Test in Claude Desktop. **This is the first demo-able milestone** — talking a quote into existence.
3. **Fleet Planner read tools**, then **LSP Executive read tools** (`business_dashboard`, `flag_anomalies` is the standout).
4. **Guarded writes** (`commit_spot_order`, `plan_routes`, `reassign_stop`) — each behind its permission action; confirm-before-acting UX.
5. **Remote/deploy + per-user auth** — only when going beyond one developer.

Start with Sales because it's the clearest "wow," it's mostly read-only, and the pricing/cost engines already exist — you're wrapping, not building.

---

## 8A. Splitting Phase 1 across two people

Split by **the contract seam, not by repo.** A pure "one does MCP, one does TMS" split leaves the TMS person under-loaded (that side is light) and the MCP person blocked waiting for endpoints. Instead, make the tool↔endpoint JSON contract the shared boundary and give each person a balanced slice that touches both sides.

### Person A — Foundation + identity (the critical path)
- MCP **scaffold**: server bootstrap, stdio transport, the **TMS HTTP client** (base URL + dev token), config.
- **`find_entity`** tool end-to-end.
- The one likely **new TMS endpoint**: customer/location name-search.
- **Dev user + permission tree** (`PRICING.view`, etc.) and the `TMS_DEV_TOKEN`.
- Owns the **contract doc** (tool name → endpoint → request/response shape).

A owns the foundation because every other tool imports the HTTP client and most need `find_entity` to turn names into IDs.

### Person B — The pricing tools (the value)
- The four wrappers: **`estimate_trip_cost`, `quote_lane`, `price_for_target_margin`, `compare_scenarios`**.
- **Verify/extend** the TMS endpoint each wraps (the margin-inverse is the one that may need a thin endpoint — B owns that call).
- Wires the working slice into **Claude Desktop** and drives the demo conversation.

Both touch MCP *and* TMS, so neither is idle (A: plumbing + 1 tool + 1 endpoint; B: 4 tools + endpoint verification).

```mermaid
flowchart TD
    Sync["Day-1 sync: agree the tool↔endpoint JSON contract<br/>+ the HTTP-client interface"]
    Sync --> A
    Sync --> B
    subgraph A["Person A — foundation"]
        A1["scaffold + HTTP client + config"]
        A2["find_entity tool"]
        A3["TMS customer-search endpoint"]
        A4["dev user + permissions + token"]
    end
    subgraph B["Person B — pricing tools"]
        B1["estimate_trip_cost"]
        B2["quote_lane"]
        B3["price_for_target_margin"]
        B4["compare_scenarios"]
    end
    A1 -.->|"unblocks (day 1)"| B
    A -->|"integrate"| Done["5 tools green in Inspector<br/>→ Claude Desktop demo"]
    B --> Done
```

### The two things that make it work
1. **Day-1 contract sync.** Before coding, agree on the HTTP-client method signature B will call and the request/response JSON for each tool. Write it in the contract doc. Now both build against it independently.
2. **Mock to unblock.** A ships the HTTP client + a *stub* `find_entity` returning a hardcoded customer id on **day 1**. B builds all four tools against the stub + a sample response, never blocked on A's real endpoint. Swap stub → real at integration.

### One risk to name
`find_entity` + the HTTP client are the **shared critical path** — if A slips, B's integration slips. Mitigate by making those two A's *first* deliverable (day 1), ahead of the endpoint/permissions work.

> **Fallback (only if the two can't sync closely):** A = the whole MCP server, B = the whole TMS side. Cleaner ownership, zero shared-path risk, but B is under-loaded and A can't fully test until B's dev user + endpoints land.

---

## 9. Open questions (resolve with jao / TMS team)

- **Per-user auth at deploy time:** how does an end user's JWT get to the MCP server in a remote setup? (OAuth pass-through? per-user config? Out of scope for local dev, but decide before deploy.)
- **`flag_anomalies` endpoint:** does a single aggregating endpoint exist, or does the MCP fan out to several reads (or does the TMS team add one)?
- **Write-tool confirmation UX:** how should a destructive/committing tool (`commit_spot_order`, `reassign_stop`) confirm intent before acting?
- **Language:** users may speak Thai. Tool *descriptions* and `find_entity` matching should tolerate Thai input — confirm test data covers it.
- **An ADR should be written** to formalize this (boundary rule, tool catalog, auth model) once the Sales slice proves the approach.

---

## 10. What success looks like

A Fleet Sales user opens Claude, types *"customer Big C wants a quote Bangkok to Chonburi, 20 tons, and they're asking for 5% off — can I still hit 15% margin?"* — and gets a correct, grounded answer in one turn, with no clicking through the TMS UI. The MCP server made three tool calls; it computed nothing itself.
