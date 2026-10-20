<!--
  AI-assisted (CS3219 AI Usage Policy disclosure):
  Tool: Claude Code (Fable 5), 2026-10-20, Leong Wei Zhi.
  Scope: drafted this page as the Notification Service's D3-style
  writeup, mirroring the Order/Credit structure of the D3 design page.
  It is a transcription of the team-decided design of record,
  docs/notification-service.md (decisions D1–D32, each made by Leong
  Wei Zhi on the dates recorded there, several via neutral options
  Q&As), the service README, foc-contracts and the merged PRs cited
  inline. The tool made no design decisions; the one editorial act is
  the section layout, copied from this wiki's D3 page.
  Reviewed by: Leong Wei Zhi (at wiki publish).
-->

# Technical Solution — D3 Design — Notification Service

The Notification Service is not a named D3 part — the course brief covers it only as the consumer in Part 3's asynchronous workflow — but it is a full fifth service, so this page answers the same questions Parts 1 and 2 of the **[D3 design page](D3-Design-Order-and-Credit-Services)** answer for Order and Credit, in the same structure. Design of record: [notification-service.md] (decisions D1–D32); service record: [notification README].

**Status: complete.** Consumer pipeline (dedupe, retry/DLQ, STOMP push) merged pre-D3; web STOMP client [#185] (D23), REST API [#205] (D24–D28), Notification Center + bell badge [#199], dedupe-table purge [#201], read-time display names [#222] (D32), `request.dropped` ingest [#214] and the bell chime [#215] all merged by 2026-10-20.

```mermaid
flowchart LR
    ORD["Order Service"]
    MQ[/"request-events<br/>topic exchange"/]
    WQ[/"work queue<br/>notification-service.request-events"/]
    RQ[/".retry (TTL 10 s)"/]
    DLQ[/".dlq (durable)"/]
    NS["Notification Service<br/>listener → idempotent processor ·<br/>REST API · STOMP gateway ·<br/>retention purge scheduler"]
    NDB[("notification-db<br/>PostgreSQL 17")]
    GW["API gateway"]
    WEB["Web SPA<br/>bell badge · Notification Center"]
    ORD ==>|"12 cataloged events,<br/>routing key = eventType"| MQ
    MQ ==>|"request.#"| WQ
    WQ ==> NS
    NS ==>|"failure, attempts left"| RQ
    RQ ==>|"TTL expiry"| WQ
    WQ ==>|"exhausted / unconvertible"| DLQ
    NS --- NDB
    NS ==>|"STOMP /user/queue/notifications ≤5 s"| WEB
    WEB -->|"REST list · unread count ·<br/>mark read (via /api/notification)"| GW
    GW --> NS
```

> ℹ️ Same conventions as the main D3 page: **(chosen: …)** cites the decision record; the decision IDs are [notification-service.md]'s D-numbers. Gaps in the numbering are superseded decisions, removed by convention (D5, D14, D29–D31).

---

## §1 Database choice & schema — `Notif F2.1 · F3`

**(chosen: PostgreSQL + Spring Data JPA — D3.)** The discriminating requirement is the same one that decided Credit's engine: **dedupe and the notification insert must commit atomically** (F2.1). The processed-event ID and the notification rows live in one schema so a single ACID transaction covers "record that I saw event X" and "create its notifications" — a redelivered event can never half-apply. The reads are simple indexed lookups (a recipient's page, an unread count), and every other service already runs Postgres, so compose carries no new engine.

Schema (JPA-derived, `ddl-auto: update` — see the main page §P4.4):

```mermaid
erDiagram
    notifications {
        bigint id PK "req"
        text recipient_id "req - platform user ID (JWT sub), indexed"
        text event_id "req - the event that produced this row"
        text event_type "req - e.g. request.accepted"
        text payload "req - the event body as stored (IDs only, D32)"
        timestamptz occurred_at "req - from the event"
        boolean is_read "req - default false (F3.2)"
        timestamptz created_at "req - list order, newest first (D25)"
    }
    processed_events {
        text event_id PK "dedupe inbox (D4)"
        timestamptz processed_at "req - indexed for the purge (issue #137)"
    }
```

One event fans out to **one `notifications` row per entry in its `parties[]`** (F1.2) — e.g. `request.accepted` notifies requester and courier, two rows, same `event_id`. The `processed_events` unique key is what makes redelivery a no-op (§5). Durable state lives only here: the broker holds in-flight messages, not service state, so database-per-service is untouched.

**Retention (D9, issue [#137]):** a scheduled purge (daily 03:00) deletes notifications **and** `processed_events` rows older than `NOTIF_RETENTION_DAYS` (default 30, F3.4). Purging the dedupe inbox reopens the window for those event IDs — accepted ([#201]): reaching it needs a delivery resurfacing ≥ 30 days later (a manual DLQ replay or an unacked delivery across an outage that long), and it would recreate rows the purge already deleted.

## §2 The pipeline — the service's "state machine" — `Notif F1 · F2`

Where Order has a request lifecycle, this service has one idempotent processing path per delivery; the interesting transitions belong to the *message*:

| Stage | What happens | On failure |
| --- | --- | --- |
| **Publish** (producer side) | Order's outbox poller publishes to the `request-events` **topic exchange** (D16), routing key = the canonical `eventType` (D18); durable exchange/queues, persistent messages (D8) | fire-and-forget for the producer: delivery trouble never affects the producing operation (F1.4) |
| **Consume** | the work queue (bound `request.#`) delivers to the listener; **manual ack only after the DB transaction commits** (NFR1.1) | broker redelivers — at-least-once |
| **Dedupe + store** | one transaction: insert `event_id` into `processed_events` + one notification row per party (D4, F2.1–F1.2) | unique-key hit = already seen → ack, no second notification |
| **Push** | after commit (`AFTER_COMMIT`), each row goes out over STOMP to `/user/queue/notifications` — inside the 5 s budget (Order NFR1.1–1.2) | push is best-effort: an offline user catches up via the REST list (F3.1) |
| **Retry** (D6) | a processing failure republishes to the TTL retry queue — 10 s, 3 total attempts (`NOTIFICATION_RETRY_*`), attempts counted in a listener-stamped header (RabbitMQ 4 resets `x-death` on client republish) | attempts left → back to the work queue on TTL expiry |
| **Dead-letter** (D7/D20/D21) | exhausted retries → durable DLQ for inspection/replay; an **unconvertible** message (unknown `eventType`, missing required field) dead-letters intact on first rejection — retrying what cannot convert could never succeed | nothing is dropped; replay after a consumer upgrade is the F1.3 path for unknown types |

Twelve event types are cataloged in [foc-contracts] (D15/D17/D18: flat typed records, no envelope, identity in the body, one fixture each): `request.created/accepted/collected/courier-arrived/completed/cancelled/dropped/expired`, the saga's `request.submitted`/`request.rejected`, and the credit domain's two reply events on the separate `credit-events` exchange, **which this service does not bind**. A new event type is a contracts release + consumer jar bump — the `request.#` binding and the publisher never change (F1.3, D16).

## §3 API design — query patterns — `Notif F3 · F1.2`

Two client-facing surfaces, both behind the gateway at `/api/notification/**` (prefix stripped in transit).

**REST (D24–D28, [#205]):** base path `/notifications/me` — the caller is always the JWT `sub`, **no route takes a user ID** (credit-service's `/credits/me` convention), so there is no path to another user's rows:

| Route | What it does |
| --- | --- |
| `GET /notifications/me?page=0&size=20[&unread=true]` | one page, `created_at` newest-first with ID tiebreak (D25 — a late-delivered event surfaces at the top, where a catch-up reader expects it; no sort parameter). `page`/`size` hand-validated (D27: ≥ 0 / 1–100, out of range → 400); `unread` deliberately as lenient as Spring's boolean binding. Platform page envelope; each element is the same `NotificationDto` the STOMP push sends — one frontend type for both |
| `GET /notifications/me/unread-count` | `{"count": n}` — what the bell badge shows; the SPA re-syncs it on load, reconnect and after writes |
| `PATCH /notifications/me/{id}` body `{"read": true\|false}` | flips one row, both directions → 204; repeats are the same 204 (D26: one ownership-scoped bulk `UPDATE`, row count checked) |
| `POST /notifications/me/read-all` | marks every unread row read in one statement → 204, also when nothing was unread |

Errors are RFC 9457 problem+json; a page past the last one is an empty page; a mark racing the retention purge can 404 on a row the client just displayed — correct, the row is gone.

**STOMP push (D2, session mechanics decided under issue [#67], built in [#185]):** endpoint `/ws` through the gateway, SockJS fallback server-side (the SPA uses native WebSocket only); clients subscribe to `/user/queue/notifications`; heartbeats 10 s/10 s. The SPA runs **one client for the whole app** (a `NotificationProvider` layout route): reconnect with 1 s→30 s exponential backoff, and on a server ERROR frame (in practice a dead token) three retries 30 s apart, then a **reported** stop — the bell greys and says "updates paused, sign in again"; recovery is a re-login. This is the system's **only standing connection** — every other frontend↔service interaction is stateless REST — so exactly one service ever pays for connection state (heartbeats, reconnects, fan-out).

**Display names (D32, [#222]):** events and stored payloads carry party **IDs only**; the web resolves `courierId` → username at read time via the gateway (`GET /api/user/users/{id}`) with the **caller's own JWT** — no service-to-service call, no internal credential (D30/D31's ingest-time lookup and internal token were superseded). SPA-side cache 10 min positive / 30 s negative TTL with in-flight dedupe; any lookup failure renders the actor-less copy (a row is never blocked on a name); copy always shows the *current* username, which D30's ingest snapshot could not.

## §4 Authorization — identity and relationship — `User F6.1`

- **REST:** the gateway has already checked signature, expiry and the denylist; the service's own JWT filter authenticates the subject and sets **empty authorities** (D28) — no route is role-gated, and the relationship check is structural: every query and write is scoped `WHERE recipient_id = :sub`. D26 doubles as the anti-oracle: a foreign row and a missing row are the same 404 (the same masking order-service adopted for its steps).
- **STOMP:** the CONNECT frame carries the bearer token — frame-level traffic never reaches the gateway's access phase, so **this service makes the denylist lookups itself at CONNECT** (D23, the one deliberate exception to gateway decision G4): the token's own `denylist:<jti>` key (G10) and the account's `denylist:user:<id>` reset/demote cutoff (G11/G12), failing **open** behind 2 s timeouts (G6 semantics). The interceptor also polices frames ([#185] review): every client SEND is refused (an unprefixed SEND to `/user/{id}/queue/notifications` would have spoofed another user's badge) and SUBSCRIBE is allowed only to the caller's own destination.
- **Accepted limit** (recorded in [notification-service.md]): revocation is checked **at CONNECT only** — an already-open socket outlives a logout elsewhere, a reset, even the token's `exp`, until it closes. The SPA closes its own socket on logout, so the exposure is a second session holding the same token, bounded by that session's lifetime.

## §5 Concurrency, duplicates & corner cases — `Notif F2.1 · F2.2`

- **The same event delivered twice** (broker redelivery, outbox re-publish, manual DLQ replay): the `processed_events` insert and the notification insert share one transaction (D4); the second delivery hits the unique key and is acked without a second notification. This is the service's equivalent of Order's `@Version` and Credit's reservation status — each consumer owns its idempotency.
- **Two deliveries processed concurrently:** both race the same unique key; exactly one transaction commits, the loser's constraint violation is treated as already-seen.
- **Out-of-order arrival** (e.g. `collected` before `accepted` after a retry): tolerated by design — each event is a self-contained fact, and the Order DB, not the event stream, is the truth the UI reads on click. The team **removed** per-entity sequencing (D19; D1's F2.4 retired with it); within one queue RabbitMQ is FIFO per publisher channel anyway, so the normal path is ordered.
- **Push racing a disconnect:** push is best-effort after commit; the row is already stored, so the REST list and unread count are the catch-up path (F3.1).
- **Mark-read racing the purge:** 404, correct — the row is gone (§3).

## §6 Integration & cross-service failure — `Notif F1.4 · F2.2 · F2.3`

| Scenario | What happens | Detection & resolution |
| --- | --- | --- |
| **Order commits a transition but the event is delayed** | notification late | Order's transactional outbox means the event cannot be *lost*, only late; the poller retries until the broker confirms (main page §P2.5) |
| **This service is down** | events accumulate | durable queue + persistent messages (D8): everything waits and is processed on restart (NFR1.2); at-least-once + dedupe make the catch-up safe |
| **Processing keeps failing** | retry then DLQ | 3 attempts / 10 s (D6), then the durable DLQ records it for inspection and replay (F2.3) — never lost, never poisoning the consumer |
| **Unknown event type arrives** (a producer upgraded first) | dead-letters intact on first rejection (D21) | replay from the DLQ after the consumer's jar bump (F1.3) — publisher needed no change |
| **user-service down during name resolution** | names missing | D32 degrades to actor-less copy; 30 s negative TTL retries soon; notifications themselves are unaffected (this service makes no outward calls — F1.1 holds with no exceptions) |
| **Redis down at CONNECT** | revocation check unavailable | fails open behind 2 s timeouts (G6 semantics): availability over revocation, bounded by the 1 h token TTL |

The producing operation is never affected by any of these (F1.4): publishing is fire-and-forget from Order's perspective, and all retry machinery lives on this side of the broker.

**Broker decoupling (D11):** all RabbitMQ code is confined to one adapter package, enforced by an ArchUnit test; events are broker-agnostic (identity in the JSON body, never AMQP headers). Dedupe lives in the service's own DB, not broker features, so the design assumes only the weakest common guarantee — events may arrive twice or late. The retry/DLQ topology is the accepted non-portable surface.

## §7 Observability & demo — `Notif F2.3`

In place: one log line per event (received / dispatched / deduped / dead-lettered); the RabbitMQ management UI (localhost:15672) showing the work/retry/DLQ depths live; the DLQ itself as the durable record of exhausted retries (F2.3). Demo steps (in the [D3 demo script](D3-Demo-Script)): a real lifecycle step pushing to the Notification Center ≤ 5 s; the same fixture published twice from the management UI → one notification, "deduped" in the log; a malformed body → DLQ on first rejection; kill the socket → badge re-seeds from `/unread-count` on reconnect.

## Open items

- **Scale-out** (team decision deferred since 2026-09-15): single-instance today; Redis is read only for the D23 denylist check, not for connection state. If N5.4 (Kubernetes) ever multiplies instances, the team then chooses Redis pub/sub vs a RabbitMQ STOMP broker relay for cross-instance WebSocket fan-out.
- **CONNECT-only revocation** stays an accepted limit (§4) — re-checking on a timer or disconnecting on a revocation event is deliberately not implemented.
- **Batch name lookup** (`GET /users/batch?ids=…`) noted as future work if D32's per-id fan-out ever warrants it (bounded today by unique couriers per 10-row page).

*Written 2026-10-20 from the design of record; [notification-service.md] remains authoritative — update it first, this page after.*

[#67]: https://github.com/AY2627S1-CS3219-P23/foc/issues/67
[#137]: https://github.com/AY2627S1-CS3219-P23/foc/issues/137
[#185]: https://github.com/AY2627S1-CS3219-P23/foc/pull/185
[#199]: https://github.com/AY2627S1-CS3219-P23/foc/pull/199
[#201]: https://github.com/AY2627S1-CS3219-P23/foc/pull/201
[#205]: https://github.com/AY2627S1-CS3219-P23/foc/pull/205
[#214]: https://github.com/AY2627S1-CS3219-P23/foc/pull/214
[#215]: https://github.com/AY2627S1-CS3219-P23/foc/pull/215
[#222]: https://github.com/AY2627S1-CS3219-P23/foc/pull/222
[notification-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/notification-service.md
[notification README]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/notification-service/README.md
[foc-contracts]: https://github.com/AY2627S1-CS3219-P23/foc/tree/main/foc-contracts
