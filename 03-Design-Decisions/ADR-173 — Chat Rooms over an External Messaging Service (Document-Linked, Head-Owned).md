# ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)

#decision #module/driver-mgmt #status/active

> Chat is **split across two systems**. TMS owns the **room + membership + access tokens** (`ChatRoom`, `ChatRoomMember`); a **separate external Chat Service** (its own repo, MongoDB-backed, Socket.IO) owns the **messages, files, and realtime transport**, keyed by a `cs_room_id`. A room is created **standalone** or **against a document** — an incident ([[ADR-171 — Driver Incident as a Referenceable Event Record]]) or a warning ([[ADR-172 — Driver Warning Letter (Severity-Graded, Incident-Linked)]]) — one room per document. A **head** owns each room (the only one who can close or invite); the document's driver is auto-added. The browser/app talks to TMS for room management and **directly to the Chat Service** for messaging, authenticated by a short-lived JWT TMS mints.

## Status

**Active — documented retroactively 2026-12-03.** TMS-side built and shipping on `saas-dev`; the web FE (`tms-2-web`) consumes it. Migrations: `a160chatroom` (both tables), `a161chatroomrefoptional` (standalone rooms — `ref_type`/`ref_id` nullable), `a162chathead` (adds `HEAD` member source). The **Chat Service itself is a separate codebase** not in the TMS or FE repos; the wire contract in the Appendix is reconstructed from its two clients (FE socket/REST calls + the TMS server-to-server client) and is the *observed* contract, not the service's own spec.

## Context

Operators need to **discuss a document** — "this incident, what do we do?" — in a thread tied to that document, with the relevant driver pulled in. Two forces shaped the design:

1. **Messaging is not TMS's competency.** Realtime fan-out, message history at scale, file storage and presigned downloads are a specialised job. Rather than build chat into the Flask monolith + MySQL, messaging lives in a **dedicated service** (Mongo + Socket.IO). TMS keeps only what it is authoritative for: **who may be in a room, and what the room is about.**
2. **Identity and authorisation must stay with TMS.** The Chat Service must not invent users or decide who can read a room. TMS mints a **signed, room-scoped token** carrying the caller's identity and a `read_only` flag; the Chat Service trusts only that signature.

## Decision

**Keep room + membership + tokens in TMS; delegate messages/files/realtime to an external Chat Service keyed by `cs_room_id`. Gate room creation on a `CHAT.create` permission; gate everything inside an existing room on membership alone.**

```mermaid
flowchart LR
    subgraph TMS [TMS API — authoritative for rooms/identity]
      CR[(t_chat_room\n+ t_chat_room_member)]
      TOK[mint chat/service JWT\nCHAT_JWT_SECRET]
    end
    subgraph CS [External Chat Service — messages/files/realtime]
      MONGO[(messages, files\nby cs_room_id)]
      SIO[Socket.IO]
    end
    FE[Web / Mobile client]
    FE -->|"REST /api/chat_rooms/*\n(create, list, token, close, members)"| TMS
    TMS -->|"S2S: create/close/reopen/members\n(5-min service JWT)"| CS
    FE -->|"chat JWT: Socket.IO + REST history/files"| CS
```

### Two entities (TMS)

**`t_chat_room`** — `ref_type` `VARCHAR(50)` NULL + `ref_id` int NULL (**polymorphic, no FK**; service-validated), `title`, `status` `Enum(ChatRoomStatus)` default `OPEN`, `cs_room_id` `VARCHAR(64)` NOT NULL (the external room id), `closed_at` / `closed_by`. `ChatRoomStatus` = `OPEN`/`CLOSED`. Constraints: `uq_chat_room_ref_group(ref_type, ref_id, group_id)` → **one room per document** (NULL refs repeat freely under MySQL, so standalone rooms are unconstrained); `uq_chat_room_cs_room_group`. Inherits `AuditMixin` + `GroupScopedMixin`.

**`t_chat_room_member`** — `chat_room_id` FK (CASCADE), `user_id` FK `m_user` (CASCADE), `source` `Enum(ChatMemberSource)`, unique `(chat_room_id, user_id)`. **Members are `m_user`, not drivers** — a driver with no linked user account cannot be a member (surfaced as a notice, not an error).

`ChatMemberSource`: `HEAD` (the owner — may close/invite), `AUTO_DRIVER` (the referenced document's driver, added automatically), `INVITED` (added by the creator/head), `CREATOR` (legacy, pre-`HEAD` rooms).

### Reference model — standalone or document-linked

`_REF_LOADERS` allows exactly `DRIVER_INCIDENT` and `DRIVER_WARNING` today; adding a new linkable document is **one loader entry, no migration**. Both refs NULL = a plain standalone room. A room tied to a document is **unique per document**; creating one for a document that already has:
- an **OPEN** room → `CHAT_ROOM_ALREADY_EXISTS` (409),
- a **CLOSED** room → **reopens the same room** (history, head, members intact).

### Membership & permission model

- **Opening/initiating a room requires `CHAT.create`** — checked **inside the service**, not via a controller decorator (the controller carries only `@verify_required`). A **head** is required on every room and must itself be `CHAT.create`-eligible; the **creator is not auto-added** unless they pick themselves as head.
- **Access to an existing room is pure membership** — an invited user needs no CHAT permission. A non-member gets `CHAT_ROOM_NOT_FOUND`, indistinguishable from a room that doesn't exist (anti-probing).
- **Member assembly on create:** head first → the document's driver as `AUTO_DRIVER` (only if the driver has an active `m_user`, else a `CHAT_DRIVER_NO_USER` notice) → `INVITED` users. `member_preview` (with `head_options` / `user_options`) shows the resulting membership, `missing_user_ids`, and notices **before** submit, and can take a raw `driver_id` to preview a room opened alongside a not-yet-saved incident.
- **Close / invite:** only `HEAD` (or legacy `CREATOR`); room must be `OPEN`.

### Two tokens, one secret

Both JWTs are **HS256 signed with `CHAT_JWT_SECRET`** (distinct from the app's `JWT_SECRET_KEY`), minted by `create_chat_token()`:

| Token | Who uses it | TTL | Claims |
|---|---|---|---|
| **chat** | browser/app → Chat Service | `CHAT_TOKEN_TTL_MINUTES` (60) | `user_id`, `name`, `group_id`, `chat_room_id`, `cs_room_id`, `read_only`, `type:"chat"`, `exp/iat/jti` |
| **service** | TMS → Chat Service (S2S) | 5 min | `iss:"tms-2-api"`, `type:"service"`, `exp/iat/jti` |

Identity is never browser-asserted — `user_id`/`name` ride **inside** the signed chat token. A member of a **CLOSED** room still gets a `read_only` chat token (read history, no send).

### External-first ordering (consistency)

Room create/close/reopen/add-members call the Chat Service **before** the local commit. If the Chat Service call fails, **nothing persists in TMS**. If the local commit fails *after* a Chat Service success, the orphaned `cs_room_id` is **logged** (no auto-retry — create is not idempotent). Errors surface as `CHAT_SERVICE_UNAVAILABLE` / `CHAT_SERVICE_ERROR` / `CHAT_SERVICE_NOT_CONFIGURED` via the [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] catalog (`CHAT_*`).

### TMS API

`/api/chat_rooms` — POST create, GET list; `GET /user_options`, `GET /head_options`, `GET /member_preview`; `GET /<id>`; `POST /<id>/token`; `POST /<id>/close`; `POST /<id>/members`. Config: `CHAT_JWT_SECRET`, `CHAT_SERVICE_URL`, `CHAT_SERVICE_TIMEOUT` (10), `CHAT_TOKEN_TTL_MINUTES` (60).

## Alternatives Considered

- **Build messaging inside TMS (MySQL + websockets in Flask/Gunicorn).** Rejected — realtime fan-out, history paging, and file storage are a poor fit for the request/response monolith; a dedicated service isolates that load and failure domain.
- **Let the Chat Service own identity/authz.** Rejected — it would duplicate the permission tree and group scoping. TMS stays the single source of identity; the Chat Service trusts only a signed, room-scoped, short-lived token.
- **FK the room→document link.** Rejected — a room points at an incident **or** a warning (and more doc kinds later); a polymorphic `(ref_type, ref_id)` with a service-side loader registry avoids a column per document type. The uniqueness constraint still enforces one-room-per-document.
- **Persist a message mirror in TMS.** Rejected — messages live only in the Chat Service; TMS stores just `cs_room_id`. (Consequence: TMS has no message search/audit — see below.)

## Consequences

- **Good:** messaging scale/realtime is someone else's problem; TMS stays small and authoritative for identity + room intent.
- **Good:** one room per document, reopen-on-closed, and the head/auto-driver model match how operators actually work a document.
- **Good:** the create-from-incident flow ([[ADR-171 — Driver Incident as a Referenceable Event Record]]) plus the `incident.created` notification ([[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]]) close the loop: incident happens → notify → open a room on it.
- **Tradeoff — a two-system consistency seam.** External-first + orphan-logging is a pragmatic saga, not a transaction; a mid-flight failure can leave a Chat Service room with no TMS row (logged, manual cleanup). No automatic reconciliation job exists.
- **Tradeoff — no message data in TMS.** No server-side message search, export, or audit; anything about message *content* must go to the Chat Service.
- **Gap — no read receipts / unread counts.** The Chat Service models no "seen"/last-read state; `read_only` is a room/token flag, not a receipt. An unread badge would need a new Chat Service capability.
- **Dependency — a shared secret + a reachable service.** `CHAT_JWT_SECRET` must match on both sides; if `CHAT_SERVICE_URL` is unset, chat is cleanly disabled (`CHAT_SERVICE_NOT_CONFIGURED`), not broken.

## Appendix — observed external Chat Service wire contract

Reconstructed from the FE (`chatServerService.ts`, `useChatRoom.ts`, `chatEvents.ts`, `type_interface/Chat.ts`) and the TMS S2S client (`app/transport/chat_service_client.py`). **Not authoritative** — the Chat Service's own repo is the source of truth; reconcile before building against it.

**Transport: Socket.IO** (`socket.io-client`), connect to `CHAT_SERVICE_URL` with `auth: { token: <chat JWT> }`, client-managed reconnection. Events:
- `message:send` (client→server) `{ text }`, **ack** `{ ok, message?, code? }` (10s timeout); `code:"token_expired"` → refresh token + resend once.
- `message:new` (server→room) = a `ChatMessage`.
- `room:joined` `{ read_only? }`, `room:closed`, `room:reopened` (server→room).
- No typing/presence events.

**REST** (chat JWT as `Authorization: Bearer`):
- `GET /rooms/<cs_room_id>/messages?limit=<n>&before=<message_id>` → `{ messages: ChatMessage[], has_more: bool }`. **Cursor pagination**, newest-first, walk backward via `before` (oldest shown id). 401 → refresh token, retry once.
- `POST /rooms/<cs_room_id>/files` — `multipart/form-data`, field `file` → one `ChatMessage` (`type:'file'`), also broadcast. Errors: 400 empty, 403 read-only, 413 too large, 503 storage down.

**`ChatMessage`**: `id` (string; also the history cursor), `room_id` (=`cs_room_id`), `user_id` (int), `name` (string|null), `type` `'text'|'file'`, `text` (string|null), `file` (`ChatFile`|null: `name`, `size`, `content_type`, `url` presigned ~1h / null when storage down), `created_at` (UTC ISO `…Z`). **Text send is socket-only; file send is REST-only; both broadcast — dedup by `id`.**

**S2S (TMS→Chat Service, 5-min service JWT):** `POST /rooms` `{group_id, ref_type, ref_id, title, member_user_ids}` → `{cs_room_id}`; `POST /rooms/<id>/close`; `POST /rooms/<id>/reopen`; `POST /rooms/<id>/members` `{user_ids}`.

## Related

- [[ADR-171 — Driver Incident as a Referenceable Event Record]] — the primary linkable document; create-chat-from-incident entry point
- [[ADR-172 — Driver Warning Letter (Severity-Graded, Incident-Linked)]] — the other linkable document (`ref_type='DRIVER_WARNING'`)
- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] — `incident.created` tells `CHAT.create` users to open a room
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — `CHAT_*` codes (incl. deprecated-but-retained `CHAT_ONLY_CREATOR_CAN_CLOSE`, `CHAT_DOCUMENT_FORBIDDEN`)
- [[Driver Management — Overview]]
