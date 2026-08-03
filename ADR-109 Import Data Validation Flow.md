---
tags: [tms, mcp, adr, import]
adr: 109
status: Proposed
date: 2026-07-02
deciders: jaoaurai
relates: [[About TMS MCP]]
---

# ADR-109: Import data-validation flow (out-of-band upload + local rules + TMS preview gate)

- **Status:** Proposed
- **Date:** 2026-07-02
- **Deciders:** jaoaurai
- **Supersedes / relates to:** ADR-108 (MCP session scoping) · [[About TMS MCP]]

> Number `109` is a placeholder — align with the external ADR series before merge.
>
> Naming note: the tool designed here as `create_upload` is exposed to the model
> as **`verify_import_file`** (renamed so trigger phrases like "verify my import
> file" bind to it directly). Internals unchanged.

## Context

The import-check tools (`src/tools/import_check/`) currently accept the user's file as a
base64 argument (`file_base64`) on `check_import_file` / `fix_import_file`. The file's bytes
therefore travel **through the model context** as a tool argument, and `fix_import_file`
echoes the entire corrected file back as base64 (`fix_import_file.py:123-126`).

Observed problem: reading/validating a user's spreadsheet is **very slow** and token-heavy.
Switching xlsx → csv helped only because csv tokenizes smaller. This confirms the bottleneck
is **bytes in the model context**, not server-side parsing (the current header read is already
bounded — `_helpers.py:61-66`, `read_only=True`, row 1 only).

Constraints:

- MCP server is **hosted** (remote); primary client is **browser-based** Claude.
- MCP has no client→server file channel, so any file passed as a tool arg = base64 = context.
- **Uploading to TMS is manual** — the MCP does not commit imports on the user's behalf.
- Desired validation depth: **data-level** — data type, format, required, enum, range.
  **No FK / cross-entity checks** against TMS in the local pass.
- TMS exposes a **side-effect-free preview (dry-run)** endpoint that authoritatively
  pinpoints errors (including FK / business rules the local pass intentionally skips).

## Decision

Move the file **out of the model context** and make validation **deterministic code**, not
LLM row-scanning. Reference the file by an opaque **token** throughout. Layer validation:
cheap local rules first, authoritative TMS preview as the final gate. The real commit upload
stays **human-only**.

### Architecture

```mermaid
flowchart LR
    Browser["Browser (Claude)"]
    MCP["Hosted MCP"]
    Upload["Upload endpoint<br/>+ blob store<br/>(our domain)"]
    Rules["Validator engine<br/>(rule code)"]
    TMS["TMS<br/>(spec + preview dry-run)"]

    Browser -->|tool calls| MCP
    Browser -->|file upload<br/>out of band| Upload
    MCP -->|spec + preview| TMS
    MCP --> Upload
    MCP --> Rules
```

### Tools

| Tool | In | Out | Notes |
|---|---|---|---|
| `list_import_types` | — | entity list | existing |
| `get_import_spec` | entity_key | columns + **rules** | existing, extend with rules |
| `verify_import_file` (né `create_upload`) | entity_key | `upload_url`, `token` | mints staging slot |
| `validate_data` | entity_key, token | L1 report | local rules, all rows |
| `apply_fixes` | entity_key, token, ops | new report + token(v+1) | server edits stored file |
| `preview_import` | entity_key, token | TMS dry-run report | authoritative gate |
| `get_file` | token | `download_url` | corrected file for human commit |

### Data shapes

Spec rules:

```json
{"name":"ship_date","required":true,"type":"date","format":"YYYY-MM-DD"}
{"name":"qty","required":true,"type":"integer","min":1}
{"name":"status","type":"enum","values":["OPEN","CLOSED"]}
```

L1 report — counts full, samples capped (~30):

```json
{
  "token":"IMP-7F3A","version":2,
  "summary":{"total_rows":5000,"rows_with_errors":37,"error_count":41},
  "by_rule":[{"column":"ship_date","rule":"date:YYYY-MM-DD","count":30}],
  "samples":[{"row":42,"column":"ship_date","value":"13/40/2025","expected":"YYYY-MM-DD"}],
  "samples_truncated":true
}
```

Fix ops — model proposes, server applies:

```json
[{"column":"ship_date","op":"reformat_date","from":"DD/MM/YYYY","to":"YYYY-MM-DD"},
 {"column":"status","op":"uppercase"},
 {"column":"qty","op":"trim"}]
```

### Sequence

```
1. list_import_types              → user picks entity
2. get_import_spec(entity)        → columns + rules (cached, tiny)

3. verify_import_file(entity)     → {upload_url, token}
   User uploads xlsx to upload_url (browser→our server, OUT OF BAND) — 0 context tokens

4. validate_data(entity, token)   → L1 report
   ├─ green → step 6
   └─ errors → step 5

5. FIX LOOP (max 3 iterations):
   mechanical errors → build ops → apply_fixes(entity, token, ops) → server edits, re-runs L1
   impossible errors → surface row/col/value to user, request corrected values / re-upload
   loop until L1 green OR cap hit OR only-impossible-left

6. preview_import(entity, token)  → TMS dry-run (authoritative: FK, business rules)
   ├─ green → step 7
   └─ errors → step 5 with TMS findings (same iteration cap)

7. get_file(token)                → download_url
   Model: "All green. Download <url>, upload to TMS manually to commit."

8. HUMAN commits upload in TMS    ← model never crosses this line
```

### Validators (code, pure functions of cell + rule)

required · type (int/decimal/string/bool) · date/datetime pattern · enum set ·
number range/min/max · string length · regex · in-file uniqueness. No TMS calls.

## Consequences

**Positive**

- Context cost = spec + reports only, **independent of file size**. 10 rows or 100k rows =
  same tokens. Eliminates the base64 bottleneck.
- Validation is deterministic and reliable — no LLM row-scanning.
- Layered gate: cheap local pass filters obvious garbage before spending TMS preview calls;
  TMS preview remains the authoritative source of truth.
- Manual-commit boundary preserved (matches current TMS policy).

**Negative / cost**

- New infrastructure: upload endpoint + blob store on our domain, token lifecycle, rule
  engine, TMS preview client.
- Extra user step: upload → token → paste (unavoidable for hosted + browser).
- Staging blobs need TTL + cleanup to avoid orphans.

**Guardrails**

- Reports always capped-samples + full-counts.
- Fix loop capped at 3 iterations; residual errors handed to human with the report.
- `preview_import` confirmed side-effect-free → model may call it without per-call confirmation.
- Commit (L4) is human-only — hard boundary; model stops at the download link.
- Model never fabricates data for impossible values.
- Each `apply_fixes` bumps a version under the token; original retained for rollback/audit.

### Token security & user binding

The browser upload (`POST {MCP_PUBLIC_URL}/import/upload/{token}`) carries **no MCP session** —
it is a plain HTTP request from the user's browser. So identity cannot be re-verified at upload
time. The **token is a bearer capability**: whoever holds it can upload. Security therefore rests
on the token's secrecy and lifecycle.

- **User binding at mint, not at upload.** `verify_import_file` runs inside the authenticated MCP
  session (user known — see ADR-108). It stores `user_id` on the token record. The file is thus
  bound to the minting user server-side; the upload endpoint never needs to authenticate.
- **Downstream scoping.** `validate_data` / `preview_import` use the token's stored `user_id` to
  select that user's TMS credentials — no cross-user access via a token.
- **Opaque, unguessable token.** ≥128-bit random. The `IMP-<ENTITY>-0001` sequential form in the
  stub is for dev only and MUST be replaced — it is guessable.
- **Short TTL** on the upload slot (minutes) — the window between mint and upload is small.
- **Single-use.** Invalidate the token for further uploads after the first successful one
  (fixes/re-validation reuse the stored bytes, not a re-upload).
- **Upload hardening.** Enforce max file size and content-type at the endpoint.
- **URLs from env.** `upload_url` / `download_url` are built from `MCP_PUBLIC_URL` (config), not
  hardcoded.

### File cleanup / retention

Staged blobs are transient — never kept indefinitely.

- **TTL sweep.** Every staged file expires (default 24h) and a background sweep deletes expired
  tokens + all their versions.
- **Terminal-state delete.** Drop the blob once the user confirms the manual TMS commit, or on
  explicit abandon.
- **Version pruning.** `apply_fixes` versions accrue under one token; keep only the last N (or drop
  intermediates once green) to bound storage.
- **Stub note.** The in-memory `_store` stub is cleared on process restart, so dev leaks nothing;
  the real blob store (S3/Redis) needs explicit TTL + a cleanup cron, and download is better served
  as a signed store URL than proxied through MCP.

## Alternatives considered

1. **AI reads the attached file and compares in context.** Rejected — puts all rows in
   context (worse than today's header-only), unreliable at scale, and harness xlsx parsing is
   the exact slow path observed.
2. **Keep base64 inbound, only fix the return side.** Rejected as primary — removes the
   `fix_import_file` echo blow-up but leaves the inbound base64 wall on hosted + browser.
3. **File path argument (server reads local disk).** Rejected — requires MCP server and file
   to share a filesystem; impossible for hosted server + browser client.

## Implementation status

Done (stub/dev level, in `src/tools/import_check/`):

- Tools `verify_import_file`, `validate_data`, `apply_fixes`, `preview_import`, `get_file` — registered
  in `server.py`.
- Legacy base64 tools `check_import_file` / `fix_import_file` — **deprecated, no longer registered**
  (so the model cannot fall back to base64); files kept importable.
- Out-of-band HTTP routes `GET/POST /import/upload/{token}` (with a minimal upload page) and
  `GET /import/download/{token}` (`upload_routes.py`), mounted via `@mcp.custom_route`, outside the
  `/mcp` bearer gate.
- Deterministic rule engine (`_rules.py`): required / int / decimal / bool / date-format / enum /
  min-max / max_length / regex; bounded report (full counts + capped samples).
- Token security in `_store.py`: opaque `secrets.token_urlsafe` token, single-use upload lock,
  24h TTL with lazy expiry, 10 MB size cap, version pruning, `user_id` field.
- URLs built from `MCP_PUBLIC_URL`.
- TTL sweep cron — hourly `_store.sweep_expired()` task started via lifespan wrap in `server.py`.

Pending (production):

- **Shared blob store** — replace the in-memory `_store` dict (dies on restart, not shared across
  instances) with S3/Redis + signed download URLs.
- **Bind `user_id`** in `verify_import_file` from the authenticated MCP session (ADR-108); scope
  `validate_data` / `preview_import` to that user's TMS credentials.
- **`reformat_date` op** in `apply_fixes` is a deliberate no-op — implement the real reparse.
- **`unique_in_file`** cross-row check in `_rules.py`.
- **Confirm the TMS preview endpoint** contract used by `preview_import`.
- Set `MCP_PUBLIC_URL` in the deploy env (else upload/download URLs are broken).
- Verify full `import src.server` in an env with `mcp` installed (dev machine had only py3.9/no deps).
