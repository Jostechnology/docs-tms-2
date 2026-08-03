# Integration — User × LINE Account

#integration #module/user #module/line #status/active

> How a TMS user's account gets bound to their LINE identity so the LINE Provider can push TMS notifications to them — and why the binding has to ride the company's own Official Account (OA).

## Overview

TMS does not talk to LINE directly. A sibling service, the **LINE Provider**, owns every LINE credential and every identity mapping. TMS only ever sends it `company_id` (the TMS `group_id`), a `tms_username`, and a ready message. See [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)|ADR-091]] for the in-app notification system this is the outbound LINE leg of, and [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] for the event boundary.

Before the Provider can push to a TMS user, that user must be **linked**: we need their LINE `userId`. The whole subtlety below comes from one platform rule.

## Why linking exists — the per-channel constraint

**A LINE `userId` is unique per channel (per OA), not per person.** The same human has a *different* `userId` under every OA. An id captured anywhere other than *this tenant's own OA* is useless — you cannot push to it through this OA.

There is no central "LINE login" that hands you a portable id. The **only** way to obtain the id that is valid for pushing through a tenant's OA is to have that OA's **own webhook** report it. So linking cannot be a backend-to-backend call — it has to physically route a message from the user *through the OA*. That is the reason for the one-time-code dance.

A second consequence: because the id is per-channel, the stored link is scoped to `(company_id, tms_id)` and remembers which channel (`oa_token`) produced it. Two tenants reusing a username (`somchai`) never collide.

## System flow

```mermaid
sequenceDiagram
  participant U as TMS User (web/mobile)
  participant T as TMS Backend
  participant P as LINE Provider
  participant R as Redis (codes)
  participant L as LINE Platform
  participant OA as Tenant's OA Webhook

  U->>T: "Connect LINE"
  T->>P: POST /api/line-oa/link/start {company_id, tms_username}
  P->>R: SETEX link:code:{company_id}:{code} = tms_username (TTL 15m)
  P-->>T: { code, deep_link, qr_code_base64, oa_basic_id }
  T-->>U: show QR / "Open LINE" button

  Note over U,L: user leaves TMS, enters the OA chat
  U->>L: taps deep link → OA 1:1 chat opens, code pre-filled
  U->>L: sends the message (this also FRIENDS the OA)
  L->>OA: POST /webhook/{token}  (MessageEvent, source.userId = OA-scoped id)
  OA->>R: consume_link_code(company_id, code) → tms_username (GET + DEL)
  OA->>OA: upsert line_tms_links (company_id, tms_id, line_id=userId, oa_token=token)
  OA-->>L: reply "เชื่อมต่อบัญชี {tms_username} เรียบร้อยแล้ว ✅"
  L-->>U: confirmation shown in chat
```

Key points:
- `code` looks like `LINK-9F3A2B`, lives in Redis for **15 minutes**, single-use (deleted on redemption).
- The `deep_link` is `https://line.me/R/oaMessage/{oa_basic_id}/?{code}` — opens the OA chat with the code already typed.
- The webhook `token` in the path **is** the OA's channel token (`oa_token`). The webhook looks it up to recover `company_id` + credentials, so the binding records the exact channel the `userId` belongs to.
- Sending the code also makes the user a **friend** of the OA, which LINE requires before any push can reach them. The flow gets this for free.

## End-user flow

From the user's side it is three taps and a confirmation — they never see codes or tokens.

```mermaid
flowchart TD
  A[Open TMS app/web<br/>Profile → Connect LINE] --> B[Screen shows a QR code<br/>+ an &quot;Open in LINE&quot; button]
  B --> C{On phone or desktop?}
  C -->|Phone| D[Tap &quot;Open in LINE&quot;]
  C -->|Desktop| E[Scan the QR with LINE]
  D --> F[Company's LINE OA chat opens<br/>with a code already typed]
  E --> F
  F --> G[Tap Send]
  G --> H[OA replies:<br/>&quot;เชื่อมต่อบัญชี … เรียบร้อยแล้ว ✅&quot;]
  H --> I[Done — TMS alerts now arrive in LINE]
  G -.code older than 15 min.-> J[OA replies: code invalid/expired]
  J --> K[Go back to TMS, tap Connect LINE again]
  K --> B
```

What the user experiences:
1. In TMS, open their profile and tap **Connect LINE**.
2. A QR code and an **Open in LINE** button appear.
3. On a phone they tap the button; on desktop they scan the QR with their phone's LINE app.
4. The company's OA chat opens with a code pre-filled — they just tap **Send**.
5. The OA replies with a Thai success message. Linking is complete; future TMS notifications arrive as LINE messages.

If the code expired (older than 15 minutes), the OA says so — they return to TMS and start again for a fresh code.

## What gets stored

One row per linked user, in the Provider's `line_tms_links`:

| Column | Meaning |
|---|---|
| `company_id` | tenant (TMS `group_id`) the link belongs to |
| `tms_id` | the TMS username |
| `line_id` | the OA-scoped LINE `userId` — the pushable id |
| `oa_token` | the OA channel the `line_id` was captured on |

Uniqueness is `(company_id, tms_id)` — **not** `tms_id` alone — precisely because `line_id` is per-channel. TMS itself stores **none** of this; the Provider is the sole owner of the mapping.

## After linking: how a push reaches the user

```mermaid
sequenceDiagram
  participant T as TMS Backend
  participant P as LINE Provider
  participant L as LINE Platform
  T->>P: POST /api/line-oa/notify {company_id, tms_usernames[], payload}
  P->>P: company_id → tenant's OA channel token
  P->>P: usernames → line_ids (line_tms_links, scoped by company_id)
  P->>L: multicast(payload) via that OA's token
  L-->>P: result; unlinked usernames are skipped, not errored
  P-->>T: { success, recipients, unlinked[] }
```

Unlinked usernames (no row yet) are returned in `unlinked` and simply skipped — a `200` with `recipients: 0` means nobody was linked, not a failure. Send those users through the linking flow first.

## Edge cases

- **Expired / reused code** → `consume_link_code` returns nothing; OA tells the user to request a new one. Codes are single-use.
- **Cross-tenant username reuse** → safe; rows are keyed by `(company_id, tms_id)`.
- **User blocks/unfollows the OA** → push delivery to that `userId` fails at LINE; the link row remains but the user must re-friend (re-link) to receive messages again.
- **One OA per company** → currently enforced Provider-side. `oa_token` is stored anyway so multi-OA per company is a later, non-breaking change rather than a reshape.
- **Customer cards are a separate path** → customer-facing event cards use `recipient_links` keyed by `customer_code`, registered via `POST /api/recipients/register`, not this user-linking flow. Same per-channel rule, different recipient model.

## Related

- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)|ADR-091]] — the notification system this LINE leg feeds
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] — the event boundary the LINE consumer sits behind
- [[User]] — the TMS side of the binding
