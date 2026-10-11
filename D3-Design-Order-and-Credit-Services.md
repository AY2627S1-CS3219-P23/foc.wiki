<!--
  AI-assisted (CS3219 AI Usage Policy disclosure):
  Tool: Claude Code (Fable 5), 2026-10-09, Leong Wei Zhi.
  Scope: drafted this D3 writeup from the D3 instructions, the D1
  backlog, the in-repo design docs (docs/architecture.md,
  docs/credit-service.md, docs/notification-service.md), the
  foc-contracts event records/fixtures, compose.yaml and the GitHub
  issue bodies. Decisions cited as decided were made by the team in the
  cited PRs/issues; the tool transcribed them. The tool made NO design
  decisions: every choice the team has not yet made is presented as a
  factual-properties comparison table marked "(open)", with the
  existing lean (if any) noted from the repo record. The task
  allocation records the README's standing member→service→N2H table
  against the live issue list; unassigned work is flagged, not
  assigned, by this document.
  Reviewed by: Leong Wei Zhi (at wiki publish).
  2026-10-10, Claude Code (Opus 5.5), Ryan Ang: the Credit content
  (architecture slice, Part 1 §3 and §6, Part 2 §1-§5, Part 3 §1 and
  §3, the demo row and open items that depend on them) brought in line
  with docs/credit-service.md after the saga redesign merged in PR #163.
  Transcribed from that doc and from PR #166 / #168; the tool made no
  design decisions. Order-side consequences are flagged for the Order
  owner, not decided here.
  Reviewed by: Ryan Ang (at wiki publish).
  2026-10-11, Claude Code (Opus 5.5), Ryan Ang: Part 2 §1-§3 and Part 3
  §6 brought in line with docs/credit-service.md as changed for issue
  #169 (a release returns credits to the lot they came from, a slice
  references its lot, a drained lot is kept, the sign-up amount and
  earned-credit lifetime are configuration, one log line per credit
  operation). Transcribed from that branch's design doc; the decisions
  are the team's and the tool made none.
  Reviewed by: Ryan Ang (at wiki publish).
  2026-10-11, Claude Code (Fable 5), Leong Wei Zhi: the D2-carryover
  backlog entries and the "no gateway" statements brought in line with
  issue #151 / PR #176 (logout denylist + OpenResty API gateway, in
  review) — status flowchart, allocation row, architecture-slice note,
  Part 4 §5 callout, demo prep lines. The gateway decisions (G1-G10)
  were made by Leong Wei Zhi via options Q&A and are recorded in
  docs/gateway.md; the tool transcribed status only.
  Reviewed by: Leong Wei Zhi (at wiki publish).
-->

# Technical Solution — D3 Design — Order & Credit Services

Answers to the D3 progress-check questions ([instructions](https://github.com/AY2627S1-CS3219-P23/foc)). Covers all five D3 parts: Order Service, Credit Service, the asynchronous workflow, containerization, and the nice-to-have plan. Demo: Week 10, 15 min + 30 min Q&A.
Related: [architecture.md] · [credit-service.md] · [notification-service.md] · [D2 design](D2-Design-User-and-Supplier-Services) · **[demo script](D3-Demo-Script)**

```mermaid
flowchart LR
    subgraph M["Merged (foundation D3 builds on)"]
        UA["user-service · supplier-service ·<br/>web SPA · compose stack"]
        NA["notification pipeline: RabbitMQ consumer ·<br/>dedupe · retry/DLQ · STOMP push"]
        CO["foc-contracts: 9 request + 2 credit events ·<br/>registry · JSON fixtures"]
    end
    subgraph P["Planned (the D3 build)"]
        ORD["order-service #12–#21 #55 #38"]
        CRD["credit-service #23–#27 #29 #39 #41"]
        NR["notification REST API #66 ·<br/>web STOMP client #67"]
        LOGOUT["logout denylist + API gateway<br/>#151/#90 · PR #176 in review"]
    end
    subgraph O["Deferred (carried from D2)"]
        RESET["recovery / reset #94"]
    end
    classDef ok fill:#1a7f37,color:#ffffff
    classDef plan fill:#9a6700,color:#ffffff
    classDef gap fill:#cf222e,color:#ffffff
    class UA,NA,CO ok
    class ORD,CRD,NR,LOGOUT plan
    class RESET gap
```

> ℹ️ Reading this page: everything marked **(chosen: …)** cites the PR/issue or meeting where the team decided it. Everything marked **(open)** is a pending team decision, presented as a factual comparison table; the "repo lean" row only states what the existing record already does, it is not a recommendation.

---

# Backlog status & task allocation

Standing allocation ([README] table) crossed with the live issue list (checked 2026-10-09; no GitHub milestones exist — scheduling lives in `sprint:`/`priority:` labels):

| Member | Core service (D3 work) | N2H | Writeup/demo sections owned |
| --- | --- | --- | --- |
| Aung Ko Khant | **Order Service build**: [#12] [#13] [#14] [#16] [#17] [#18] [#20] [#21] [#55] [#38] | N4 centralized logging [#47] | Part 1; Part 3 §1/§3 (producer side) |
| Ryan Ang Jun Wen | **Credit Service build**: [#23] [#24] [#25] [#26] [#27] [#29] [#39] [#41]; strike the stale "Order/Credit DB open" marker in [architecture.md] once §P2.1 is confirmed | N2 request history [#45] (labeled `service: order` — coordinate with Aung) | Part 2 |
| Leong Wei Zhi | **Notification completion**: REST API [#66], web STOMP client [#67], [#30] [#54] [#137]; D2 leftovers [#112] [#114] [#115] [#116] [#117] | N1 ratings [#44] (labeled `service: user` — coordinate with Kwey) | Part 3 §2/§4–§6; [demo script](D3-Demo-Script); page upkeep |
| Kwey Xiu Xi | **User Service leftovers**: [#94] [#98] [#109] [#138] [#147] [#154] (logout denylist [#151]/[#90] left this list — implemented with the API gateway in PR [#176], in review) | N5 cloud deployment / CI-CD [#48] (pairs with Part 4) | Part 4 |
| Alastair Tan Choon Wei | **Supplier NFRs**: caching [#36], capacity [#37]; co-owner of the order↔supplier reference decision (Part 1 §2 — his service is the referenced one) | **(open — see Part 5)** | Part 1 §2; Part 5 |

> ✍️ Flags for the team:
> 1. **No Order or Credit issue has an assignee yet.** Assign [#12]–[#21]/[#55]/[#38] and [#23]–[#29]/[#39]/[#41] on GitHub so the table above matches the live record before the D3 session.
> 2. **Alastair has no N2H** — the D3 brief requires every member to contribute at least one N2H feature's worth of effort. Candidates in Part 5 §3; team decision owed.
> 3. Leong carries the most open assigned issues (5 + demo + notification backlog); the Part 3 split above keeps his share to the already-built consumer side.

---

# Architecture (D3 slice)

The D3 slice of [architecture.md]: the two new services, their databases, the calls they make, and the async paths. One domain and one database per service; services interact only via published APIs (database-per-service). The "no gateway — browser calls each service directly" state this page described is superseded by PR [#176] (in review): an OpenResty API gateway becomes the only published API entry, verifying JWTs and rejecting denylisted (logged-out) tokens on every route ([#151]; decisions G1–G10 in `docs/gateway.md`). The diagram below keeps the service-to-service view — post-merge, every WEB edge runs through the gateway.

```mermaid
flowchart LR
    WEB["Web SPA"]
    ORD["Order Service<br/>scheduler: expiry, auto-complete"]
    CRD["Credit Service<br/>scheduler: lot expiry, redistribution"]
    USR["User Service"]
    SUP["Supplier Service"]
    NOT["Notification Service"]
    MQ[/"RabbitMQ<br/>request-events · credit-events"/]
    ODB[("order-db (open)")]
    CDB[("credit-db")]
    WEB --> ORD
    WEB --> CRD
    ORD -->|"validate pickup F1.1.1 ·<br/>1 km rule F8.1"| SUP
    MQ ==>|"submitted · completed ·<br/>cancelled · expired"| CRD
    CRD ==>|"credit.reserved ·<br/>credit.reservation-rejected"| MQ
    MQ ==>|"reservation replies"| ORD
    ORD ==>|"event per transition F0.2"| MQ
    MQ ==> NOT
    NOT ==>|"STOMP ≤5 s NFR1"| WEB
    ORD --- ODB
    CRD --- CDB
```

Vocabulary: the domain object is a **request** (decision D22 in [notification-service.md] renamed order→request everywhere — events, packages, API nouns); "Order Service" remains the service's name.

---

# Part 1 — Order Service

## §1 Database choice & schema — `F0.1 · F1.1 · NFR1`

**(open)** — [architecture.md] lists the Order DB engine as a pending team decision. Factual comparison:

|   | PostgreSQL + Spring Data JPA | MongoDB + Spring Data MongoDB |
| --- | --- | --- |
| Multi-row ACID transaction (state flip + timestamps + outbox row, if chosen in §P2.5) | yes, default | multi-document transactions require a replica set |
| Atomic conditional update for single-winner transitions (§6) | single `UPDATE … WHERE status='CREATED'`, or JPA `@Version` | single-document `findAndModify` equivalent |
| Request shape | fixed columns — the request record has a stable, flat shape (see below) | flexible documents — no schema migration needed on field changes |
| List/filter queries (state, supplier, courier, paging — F2, §4) | SQL + JPA paging, as in supplier-service | query API + indexes, equivalent capability |
| Migration tooling already in the repo | Flyway (user-service precedent, [#147]) | none in repo |
| Team precedent | user, supplier, notification, credit (per [credit-service.md] D1) all chose PostgreSQL | none |
| Compose footprint | one more `postgres` container (pattern exists ×3) | first `mongo` container + new ops knowledge |

Repo lean (factual): every implemented service runs PostgreSQL; the mentor question "justify based on order data, consistency and scalability" is answerable for either engine — the consistency column above is the discriminating one for atomic state transitions.

Proposed schema (**bold = NOT NULL**; fields marked ✧ exist only under the snapshot/hybrid option of §2's open decision):

```mermaid
erDiagram
    requests {
        bigint id PK "req"
        bigint requester_id "req - JWT sub of creator"
        bigint courier_id "opt - null until accepted"
        bigint supplier_id "req - pickup, Supplier service id (F1.1.1)"
        text supplier_name "opt - snapshot at creation (open, see §2)"
        text dropoff_location "req - free text (F1.1)"
        text item "req - what to fetch (F1.1)"
        int credit_amount "req - integer >= 1 (F1.1.3)"
        text status "req - CREATED/ACCEPTED/COLLECTED/COMPLETED/CANCELLED/EXPIRED (F0.1)"
        timestamptz deadline "req - must be future at creation (F1.1.2)"
        timestamptz accepted_at "opt"
        timestamptz collected_at "opt"
        timestamptz arrived_at "opt - starts the 1 h auto-complete clock (F7.2)"
        timestamptz created_at "req"
        bigint version "req - optimistic lock"
    }
```

`credit_amount` is the reward reserved against the requester (Credit F2.1); `status` holds exactly the six D1 states, with `COMPLETED`/`CANCELLED`/`EXPIRED` terminal (F0.1.1). No credit balance is stored here — balances live only in the Credit Service (database-per-service).

## §2 References to other services' data — `F1.1.1 · F8.1`

A request references a **supplier** (pickup, validated at creation via sync REST — Order → Supplier, [architecture.md] dependency table) and two **users** (requester, courier) by their service-owned IDs; the JWT `sub` is the same platform user ID used in event `parties[]`.

What happens when referenced data changes is the question D2 explicitly punted here ("rename/snapshot question goes to Order Service design", [D2 open items](D2-Design-User-and-Supplier-Services#open-items)) — supplier **delete** is already decided: hard delete, with a future guard that deleting a supplier with outstanding orders is rejected ([supplier-service.md] D5, team meeting 2026-09-29).

**(open)** — how a request carries supplier/user display data:

|   | ID reference only | Full snapshot at creation | Hybrid: ID + display snapshot (name, location) |
| --- | --- | --- | --- |
| Supplier renamed while request active | listing shows new name (live lookup) | shows name as at creation | ID resolves live where possible; snapshot shown for history |
| Supplier hard-deleted (guard rejects only *outstanding* orders — completed ones survive) | completed request can no longer resolve the name | unaffected | unaffected (snapshot keeps the record readable) |
| User soft-deleted then purged on day 31 ([user-service README]) | order history shows an unresolvable ID | unaffected | unaffected |
| Runtime coupling when listing requests | every list call fans out to Supplier/User | none | none for display; live lookup only when acting |
| Storage | minimal | duplicates every display field | duplicates 2–3 fields |
| Repo precedent (factual) | — | the event records in [foc-contracts] already carry flat `pickupLocation`/`dropoffLocation` strings rather than bare IDs | same precedent |

## §3 State machine — `F0 · F3–F8`

```mermaid
stateDiagram-v2
    [*] --> PENDING : POST /requests (publishes request.submitted)
    PENDING --> CREATED : credit.reserved
    PENDING --> REJECTED : credit.reservation-rejected
    PENDING --> CANCELLED : no reply within the waiting time
    CREATED --> ACCEPTED : courier accepts (F3.1)
    ACCEPTED --> CREATED : courier cancels (F5.2, relist)
    ACCEPTED --> COLLECTED : courier marks collected (F4.1)
    COLLECTED --> COMPLETED : requester confirms (F7.1)<br/>or auto 1 h after arrival (F7.2)
    CREATED --> CANCELLED : requester cancels (F5.1)
    CREATED --> EXPIRED : deadline passes (F6.1)
    ACCEPTED --> EXPIRED : deadline passes before collect (F6.2)
    REJECTED --> [*]
    COMPLETED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
```

**(chosen: the credit side of every transition is a saga by choreography — [credit-service.md] D7–D9, [#163].)** Order makes **no synchronous call** to the Credit Service. It publishes request events and reacts to `credit.reserved` or `credit.reservation-rejected`; a new request starts as `PENDING` and is hidden from couriers until the reservation is confirmed.

Every transition is **atomic inside the service** — a compare-and-set on the current state (mechanism: §6); the loser of any race gets `409 Conflict` problem+json naming the actual state. Every transition publishes exactly one event (F0.2). `CourierArrived` is an **additional non-state event** sent while `COLLECTED` (F4.1.1–F4.1.2) — it notifies the requester and starts the F7.2 clock, but is not a state of its own.

| From → To | Trigger | Who may trigger | Conditions | Credit effect (async, on the event; keyed by the request ID) | Event | Invalid attempt → |
| --- | --- | --- | --- | --- | --- | --- |
| — → PENDING | `POST /requests` | any authenticated user (becomes requester) | supplier exists (F1.1.1) · deadline in future (F1.1.2) · integer reward ≥ 1 (F1.1.3) | reserve, or record the refusal | `RequestSubmitted` | 400 field errors |
| PENDING → CREATED | `credit.reserved` arrives | system | state PENDING | — (now held) | `RequestCreated` | a reply for a request no longer PENDING is ignored |
| PENDING → REJECTED | `credit.reservation-rejected` arrives | system | state PENDING | — (nothing held) | `RequestRejected` | same |
| PENDING → CANCELLED | no reply within Order's waiting time | system | state PENDING | release (records the request as released even if nothing was reserved, so a late reservation cannot happen) | `RequestCancelled` | — |
| CREATED → ACCEPTED | `POST /requests/{id}/accept` | any user **except the requester** | state still CREATED (single winner, §6) · 1 km rule against the courier's active requests (F8.1) | — (reservation already held) | `RequestAccepted` | 403 self-accept · 409 already taken/terminal · 422 proximity |
| ACCEPTED → COLLECTED | `POST /requests/{id}/collect` | assigned courier only | state ACCEPTED | — | `RequestCollected` | 403 not the courier · 409 wrong state |
| (no change) | `POST /requests/{id}/arrive` | assigned courier only | state COLLECTED | — | `CourierArrived` (starts F7.2 clock) | 403 / 409 |
| COLLECTED → COMPLETED | `POST /requests/{id}/complete` or scheduler 1 h after arrival (F7.2) | requester, or system | state COLLECTED | transfer → courier | `RequestCompleted` | 403 not the requester · 409 wrong state · a redelivered event changes nothing in Credit (Credit NFR2.2.1) |
| ACCEPTED → CREATED | `POST /requests/{id}/cancel` | assigned courier | before collection (F5.2.2 rejects once COLLECTED) | — (reservation stays held; request relists, F5.2.1) | **(open — Order owner)**: not `request.cancelled`, which the Credit Service treats as final and releases on ([credit-service.md] "What this design needs from other services") | 403 / 409 |
| CREATED → CANCELLED | `POST /requests/{id}/cancel` | requester | state CREATED only (F5.1.1) | release | `RequestCancelled` | 403 / 409 (e.g. accepted first) |
| CREATED → EXPIRED | expiry mechanism (open, §P2.5 table E) | system | deadline passed, never accepted (F6.1) | release | `RequestExpired` | — (accept arriving after expiry gets 409) |
| ACCEPTED → EXPIRED | expiry mechanism | system | deadline passed before collection (F6.2) | release | `RequestExpired` | — |

COLLECTED never expires (F6.3). F6.4 re-release of an expired request = a brand-new `POST /requests` (new reservation, new id).

> ✍️ Flags for the Order owner (from [credit-service.md], "What this design needs from other services" and "Requirements to revise"):
> 1. `PENDING` and `REJECTED` are two states beyond D1's six. §1's schema and §4's queries above still list the six; Order F0.1, F1.1, F1.1.4 and Credit F2.1.3 need rewording by the team.
> 2. An insufficient balance is no longer a 422 on `POST /requests`: the request is accepted as `PENDING` and ends `REJECTED` shortly after.
> 3. The waiting time before a `PENDING` request is cancelled is Order's to set.

## §4 API design — query patterns — `F2 · NFR1.1`

Proposed contract (no code yet — align when endpoints land, as D2 did for supplier writes). Transition actions are the POSTs in §3's table; queries:

| Endpoint | Returns | Access |
| --- | --- | --- |
| `GET /requests?state=CREATED&page=&size=` | open errands for couriers (F2.1), paged like supplier listing | any authenticated |
| `GET /requests/{id}` | full request detail | requester, assigned courier, or ADMIN/OWNER |
| `GET /requests/mine?role=requester&state=` | caller's requests as requester | the caller |
| `GET /requests/mine?role=courier&state=` | caller's assigned deliveries | the caller |
| `GET /users/{id}/requests` | any user's requests (admin view) | ADMIN/OWNER |

Validation mirrors D2's conventions: Bean Validation on the request DTO, RFC 7807 `problem+json` with the cause in `detail`, 401 missing/invalid token, 403 wrong role or relationship, 409 state conflicts.

## §5 Authorization — identity *and* relationship — `User F6.1 · Order F8`

Two checks on every mutating call, both backend-enforced (never only hidden UI controls — the D2 pattern):

1. **Identity/role** from the JWT (`sub`, `role`), verified locally with the shared secret as in every other service.
2. **Relationship** from the request row: `requester_id` / `courier_id` compared against `sub`.

| Action | USER (unrelated) | Requester | Assigned courier | ADMIN/OWNER |
| --- | --- | --- | --- | --- |
| accept | ✅ (becomes courier) | ❌ 403 self-accept | n/a | role alone grants nothing — admins don't deliver |
| collect / arrive | ❌ 403 | ❌ 403 | ✅ | ❌ 403 |
| complete | ❌ 403 | ✅ | ❌ 403 | ❌ 403 |
| cancel | ❌ 403 | ✅ from CREATED | ✅ from ACCEPTED | ❌ 403 |
| view detail | ❌ 403 | ✅ | ✅ | ✅ (read-only oversight) |

**Same student as requester and courier at once** (mentor question): requester/courier are *modes*, not roles (D2 §1) — one account may hold open requests *and* deliveries simultaneously; the only restriction is per-request (`caller ≠ requester` on accept, F6.1.1). The F8.1 proximity rule is computed **entirely server-side**: it compares the stored `latitude`/`longitude` of the new request's supplier against the suppliers of the courier's own ACCEPTED/COLLECTED requests ([supplier-service.md] D6 stores coordinates for exactly this) — no client-supplied location is trusted.

## §6 Concurrency & corner cases — `F3.1.2 · NFR2.2`

**(open)** — the single-winner mechanism:

|   | Conditional UPDATE (`… SET status='ACCEPTED', courier_id=? WHERE id=? AND status='CREATED'`, check rows-affected) | Optimistic `@Version` + retry | Pessimistic `SELECT … FOR UPDATE` |
| --- | --- | --- | --- |
| Two couriers accept simultaneously | exactly one row updated; other sees 0 rows → 409 | one commit wins; loser gets `OptimisticLockException` → mapped to 409 | second blocks until first commits, then fails the state check |
| Accept vs cancel/expiry at the same instant | same single-statement guarantee | same, via version bump | same, via lock ordering |
| Extra reads/retries | none | retry loop on conflict | lock held across the transaction |
| Repo precedent (factual) | — | user-service ([#135]) uses `@Version` | [credit-service.md] D2 uses pessimistic row locks |

Corner cases (answered identically under any option, because every transition is one atomic CAS):

- **Acceptance arrives together with cancellation/expiry:** both race on `status='CREATED'`; exactly one wins, the other returns 409 with the actual state. If expiry wins, `request.expired` is published and the Credit Service releases; a late accept cannot resurrect the request (terminal state).
- **Completion submitted twice** (double-click, or manual confirm racing the F7.2 auto-complete): the state CAS admits one `COLLECTED→COMPLETED`; only the winner publishes `request.completed`, and a redelivered copy changes nothing in the Credit Service (Credit NFR2.2.1) — one payment, ever.
- **Courier cancels while requester confirms completion:** cancel requires ACCEPTED, complete requires COLLECTED — disjoint preconditions, so no interleaving produces both.

---

# Part 2 — Credit Service

## §1 Database choice & data model — `F1 · F4 · F5 · NFR2`

**(chosen: PostgreSQL + Spring Data JPA — [credit-service.md] D1, with `@Transactional` for F5/NFR2.1.)** SQL over NoSQL because the core operations are multi-row invariant-preserving transactions: a transfer touches two accounts, a held-credits record, credit lots and two history rows **in one commit**. The closed-economy invariant (`Σ available + reserved + pool = credits ever created`) is checked over exactly these rows.

Data model ([credit-service.md] "Database", transcribed; it is the Flyway V1 schema merged in [#166], amended for [#169] so a slice references its lot and a drained lot is kept). User and request IDs are opaque strings, since they belong to other services:

```mermaid
erDiagram
    credit_account ||--o{ credit_reservation : "requester of"
    credit_account ||--o{ credit_lot : owns
    credit_account ||--o{ credit_history : "has"
    credit_reservation ||--o{ credit_reservation_slice : "taken from"
    credit_lot ||--o{ credit_reservation_slice : "funded"
 
    credit_account {
        varchar user_id PK
        integer available "CHECK >= 0"
        integer reserved "CHECK >= 0"
        timestamptz created_at
    }
    credit_reservation {
        varchar request_ref PK "the order's ID"
        varchar requester_id FK
        varchar courier_id FK "null until transfer, required when TRANSFERRED"
        integer amount "CHECK > 0 while HELD"
        varchar status "HELD, REJECTED, TRANSFERRED, RELEASED"
        timestamptz created_at
        timestamptz settled_at "null while HELD"
    }
    credit_reservation_slice {
        bigint id PK
        varchar request_ref FK
        bigint lot_id FK "the lot the credits came from"
        integer amount "CHECK > 0"
        timestamptz earned_at
        timestamptz expires_at "null = never"
    }
    credit_lot {
        bigint id PK
        varchar owner_id FK
        integer remaining "CHECK >= 0"
        timestamptz earned_at
        timestamptz expires_at "null = never"
    }
    credit_history {
        bigint id PK
        varchar user_id FK
        varchar type
        integer amount "CHECK > 0"
        varchar request_ref "null if not for a request"
        timestamptz occurred_at
    }
    common_pool {
        smallint id PK "always 1"
        integer balance "CHECK >= 0"
    }
    redistribution_run {
        char period PK "e.g. 2026-10"
        integer distributed
        integer remainder
        timestamptz ran_at
    }
    outbox_event {
        uuid event_id PK
        varchar event_type
        text payload
        timestamptz created_at
        timestamptz sent_at "null = not yet published"
    }
```

Beyond the account, the held-credits record, the lots and the history, the schema holds the slices a reservation drew from each lot (each slice references its lot, and a lot spent to zero is kept so a release can refill it), the common pool, one row per month already redistributed (`redistribution_run`), and the outbox of replies waiting to be published (`outbox_event`, D10). A held-credits record has four statuses: `HELD`, `REJECTED` (a refusal, recorded so a redelivery gets the same answer), `TRANSFERRED` and `RELEASED`. A transfer writes two history rows, `TRANSFER_OUT` for the requester and `TRANSFER_IN` for the courier.

**Reserved vs total consistency:** `available` and `reserved` are columns on one account row, updated in the same transaction as the held-credits record and its lot slices — a reservation is never reflected in one place and not the other. Total is never stored; it is `available + reserved` when read. **Pessimistic row locks** in a fixed order (the record, then accounts by ascending user ID, then the common pool) make competing operations queue instead of reading stale balances (D2), and a user's lots are read and changed only under that user's account lock; the `request_ref` primary key makes every reserve/release/transfer happen once per request (D3, NFR2.2).

## §2 Initial credit allocation — `F1.1 · User F1`

**(chosen: get-or-create inside the Credit Service, idempotent by the unique user ID — [credit-service.md] D6, [#163].)** The User Service makes **no call** at sign-up. The account is created with `available = 5, reserved = 0`, as one non-expiring lot, the first time a trusted user ID is seen (the amount is configuration, `CREDIT_SIGN_UP_CREDITS`, default 5, and applies to accounts created after it is set): a balance or history read (the JWT's user), or the first request event that names the user. The `user_id` primary key makes this happen once per user — a repeat finds the existing row and allocates nothing.

**(chosen: 5 — [credit-service.md] D6, as D1 F1.1 committed.)** The amounts that were compared:

|   | 5 (as per D1 F1.1) | 20 | 50 |
| --- | --- | --- | --- |
| Errands affordable at minimum reward 1 before earning | 5 | 20 | 50 |
| D1 document change needed | none | amend F1.1/F1.1.2 | amend F1.1/F1.1.2 |
| Effect on closed economy | smaller circulating pool; new users must courier early to spend more | mid | larger float per account |

**(chosen: provision on first sight of the user, the third column — [credit-service.md] D6.)** With no sign-up call there is no "sign-up succeeded but provisioning failed" step left to handle. The options that were compared:

|   | Fail the sign-up verify step | Accept sign-up, retry provisioning async | Lazy-provision on first credit read |
| --- | --- | --- | --- |
| User visible effect | sign-up errors until Credit is back | account works; balance appears when retry lands | account works; first profile view provisions |
| Window with an account but no credit row | none | until retry succeeds | until first read |
| Extra moving parts | none | retry queue/scheduler in user-service | provisioning path in a read endpoint |
| Invariant | every verified account has an account row | eventually | eventually |

As decided, "first credit read" is wider than the column says: the first request event naming the user creates the account too, so a user who submits a request before ever opening their balance is still provisioned.

## §3 Reservation, transfer, release — `F2 · F3 · F5 · NFR2`

**(chosen: a saga between the Order and Credit Services, by choreography — [credit-service.md] D7–D9, [#163].)** No synchronous call exists between the two services. Each operation is one **`@Transactional`** unit in the Credit Service, started by a request event and keyed by the request ID; a reservation's reply is written to an outbox table in the same transaction and published from there (D10).

- **Reserve** (`request.submitted`): with enough available balance (F2.1.2/F2.1.3 — checked in-transaction, under the account's row lock), the amount moves available→reserved, a `HELD` record is written with one slice per lot it drew from, soonest expiry first and the non-expiring sign-up lot last (D4), and `credit.reserved` is published. Otherwise a `REJECTED` record is written and `credit.reservation-rejected` is published, and Order ends the request as `REJECTED` (Order F1.1.4). The answer is no longer immediate — the request waits as `PENDING` ([credit-service.md] "Requirements to revise").
- **Release** (`request.cancelled`, `request.expired`): `HELD → RELEASED`; each slice returns to the lot it was taken from, so no lot is created and the credits keep their expiry and place in the spend order. A repeat changes nothing. With no record yet, an amount-0 `RELEASED` record is written so a late `request.submitted` is ignored.
- **Transfer** (`request.completed`): `HELD → TRANSFERRED`, requester's `reserved` down, courier's `available` up as a **new lot earned now** (3-month expiry clock starts, D4; the lifetime is configuration, `CREDIT_EARNED_CREDIT_LIFETIME_MONTHS`), two history rows. A repeat changes nothing (NFR2.2.1); a crash mid-transfer rolls back whole and the unacknowledged event is redelivered (F5.1.1).

What each event does in every record status is the table in [credit-service.md] "How each event is handled"; how lots are spent, returned and expired, with a worked example, is the section of that name; the failure matrix is its "Failure and retry behaviour". The three operations are implemented and tested in [#169]; nothing reaches them end to end until the reply outbox, the listener and the read API land.

```mermaid
sequenceDiagram
    participant R as Requester (web)
    participant O as Order Service
    participant B as RabbitMQ
    participant C as Credit Service
    R->>O: POST /requests/{id}/complete
    O->>O: CAS COLLECTED→COMPLETED (one winner)
    O-->>R: 200
    O-)B: request.completed (request-events)
    B-)C: delivered to Credit's own queue
    C->>C: one tx: HELD→TRANSFERRED, reserved−, available+ (new lot), 2 history rows
    C-->>B: ack after commit (balances visible ≤5 s, NFR1.1)
    Note over B,C: same event redelivered → record already TRANSFERRED, no second payment
```

## §4 Interfaces and who may call them — `F4 · User F8.1`

| Interface | Operations | Callers |
| --- | --- | --- |
| **Credit account REST API** (read-only) | `GET /credits/me` — own balances (F4.1) · `GET /credits/me/history` — own transaction history, paged, with amount and date-range filters (F4.1.2–3) | Web (the JWT caller's own data only) |
| **Request events consumed** (`request-events` exchange) | `request.submitted` → reserve · `request.completed` → transfer · `request.cancelled` / `request.expired` → release | published by the Order Service |
| **Reply events published** (`credit-events` exchange) | `credit.reserved` · `credit.reservation-rejected` | consumed by the Order Service |

There is **no internal operations API**: the User Service does not provision (§2) and the Order Service does not call reserve, release or transfer (§3). The REST API changes no balance, apart from creating the caller's account on first read (§2).

The REST contract, as proposed in [#168] (not merged yet — [credit-service.md] "Read API contract" once it is):

```json
GET /credits/me
{ "available": 5, "reserved": 0, "total": 5 }

GET /credits/me/history?page=&size=&minAmount=&maxAmount=&from=&to=
{
  "content": [
    { "id": 42, "type": "RESERVE", "amount": 3, "requestRef": "r-1", "occurredAt": "2026-10-10T08:00:00Z" }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1
}
```

- The page is supplier-service's `PageResponse` shape; `page` from 0, `size` default 20, 1 to 100. A page past the last one is 200 with empty `content`.
- Order is fixed: `occurredAt` descending, then `id` descending. No sort parameter.
- Filters are optional and combine: `minAmount` / `maxAmount` inclusive, `from` inclusive, `to` exclusive. `from` and `to` are full ISO-8601 instants with an offset, like `occurredAt` (`2026-10-10T08:00:00Z`); a date alone is a 400. The web page sends UTC.
- `amount` is always positive; whether a row is a gain or a loss follows from `type`. `requestRef` is null for rows not about a request.
- 400 problem+json for an invalid filter, a `page` below 0 or a `size` outside 1 to 100; 401 for a missing or invalid token; never 404: an account always exists, and no history is an empty page.

## §5 Cross-service failure & incomplete operations — `NFR2 · Order F1.1.4`

The two mentor scenarios, and what detects/repairs each:

| Scenario | What happens | Detection & resolution |
| --- | --- | --- |
| **A request is saved, but its reservation never completes** (the event or the reply is lost or delayed, or Credit is down) | the request stays `PENDING`, hidden from couriers | Order saves the request first and only then publishes `request.submitted`, so a reservation never exists without a request behind it. Credit down: the event waits in Credit's durable queue. No reply within Order's waiting time: Order cancels the request and publishes `request.cancelled`, which releases a reservation that happened anyway ([credit-service.md] failure table) |
| **Request completed, but Credit temporarily down for the transfer** | request row says COMPLETED, payment pending | Order completes regardless; `request.completed` waits in Credit's durable queue and the transfer runs when Credit is back. A failure while processing goes to Credit's retry queue, then its dead-letter queue for inspection (D11). A redelivered event is safe: the record's status lets the transfer happen once |
| **Account deleted with non-zero balance** (User F3.1.3 purge, F6.1.3 admin removal) | credits would vanish — breaks the closed economy | **(open)** — [credit-service.md] open item, table below |

**(chosen: transactional outbox + relay — [credit-service.md] "What this design needs from other services", [#163])** — how Order orders its two effects (local commit + event), i.e. the consistency pattern. The Credit Service uses the same pattern for its replies (D10). The options that were compared:

|   | Transactional outbox + relay | Publish/call after commit + periodic reconciliation | Manual repair via DLQ/ops |
| --- | --- | --- | --- |
| Event lost after DB commit possible? | no (outbox row commits with the state flip; relay retries) | yes, in the crash window — the reconciler re-emits | yes, until noticed |
| Duplicate events produced | yes (at-least-once) — safe: consumer dedupes by `eventId` (D4/D19, already built) | yes — same safety | n/a |
| New infrastructure | outbox table + poller in order-service | sweep job comparing states | none |
| Repo precedent (factual) | none yet — order-service is the system's first event **producer** | the sweep pattern matches the three existing `@Scheduled` jobs | DLQ already exists ([notification-service.md] D7) |

> ✍️ Order owner: the outbox above is a requirement the Credit design places on order-service (a lost `request.submitted` strands a request; a lost `request.completed` leaves a courier unpaid). Confirm it when the producer is built.

**(open)** — account closure → credit cleanup:

|   | `user.deleted` event consumed by Credit | Sync call from the user-service purge scheduler | Periodic reconciliation job in Credit |
| --- | --- | --- | --- |
| Where the trigger lives | new event type + queue (publisher changes not needed per Notif F1.3's convention, but Credit grows a consumer) | the day-31 purge ([user-service README]) already iterates deletable accounts | credit-side sweep asks User which of its accountIds still exist |
| Failure window | until event consumed (retry/DLQ protects) | purge blocks on Credit availability | up to one sweep period |
| Closed-economy effect | balance → common pool on consumption | balance → common pool in the purge transaction boundary | pool credited at sweep |

---

# Part 3 — Asynchronous workflow

## §1 Which workflow, and why not synchronous — `F0.2 · Notif F1`

**(chosen: request state-change fan-out — Order publishes one event per transition; Notification consumes, stores, and pushes to both parties. The consumer half is merged and tested; Order is the missing producer.)** The Order↔Credit saga (Part 2 §3) is a second event-driven workflow on the same broker. Candidates considered in the team record:

| Workflow | Sync or async | Why |
| --- | --- | --- |
| Request state change → notify requester & courier | **async** (this one) | the business op must not wait for, or fail because of, notification delivery (Notif F1.4); fan-out to parties the producer shouldn't know about (F1.2–F1.3); ≤5 s visibility (Order NFR1) needs push, not polling |
| Credit reserve / transfer / release | **async** (saga by choreography — D7–D9 in [credit-service.md]) | no synchronous call exists between Order and Credit: Order publishes `request.submitted` and the request waits as `PENDING` for `credit.reserved` or `credit.reservation-rejected`; transfer and release follow `request.completed` / `request.cancelled` / `request.expired`. Rejecting creation on insufficient balance (F1.1.4) is therefore no longer immediate ([credit-service.md] "Requirements to revise") |
| Sign-up credit provisioning | none — no call is made | the Credit Service creates the account the first time it sees the user ID (D6 in [credit-service.md]) |

Participants: **order-service** (producer) → **RabbitMQ** → **notification-service** (consumer) → **web** (STOMP push). Technology **(chosen: RabbitMQ — [notification-service.md] D1)**: at-least-once delivery with persistent messages and durable queues (NFR1.1–1.2), broker-native TTL retry and dead-lettering (D6/D7) — reliability features the team would otherwise hand-build; one extra container in compose is the operational cost. The saga adds **credit-service** as a second consumer of `request-events` (on its own queue, bound to the four events it acts on) and as the producer on a second topic exchange, `credit-events`, whose replies **order-service** consumes.

## §2 Event-driven, not message-based — `Notif F1.3`

This is **event-driven**: the producer states a fact (`request.accepted`) on a **topic exchange** `request-events` with routing key = event type, and does not know its consumers (D16). New consumers bind without publisher changes (Notif F1.3). (A message/command design — "send notification X to user Y" — would couple Order to notification concerns and was not taken.)

## §3 Event schema and a sample payload — `F0.2`

Flat typed records, no envelope (D17); one canonical identity per event in `EventTypeRegistry`, dispatched on the body's `eventType`, never broker headers (D18). The canonical fixtures live in [foc-contracts] `src/main/resources/contracts/`; `request-created.example.json`:

```json
{
  "eventType": "request.created",
  "eventId": "9b2f6b3c-1e9d-4d55-8f6a-0c2f4a7d9e21",
  "occurredAt": "2026-09-19T08:00:00Z",
  "producer": "order-service",
  "correlationId": "corr-7f3a1c9e",
  "parties": ["usr-req-1001"],
  "requestId": "req-20260919-0042",
  "requesterId": "usr-req-1001",
  "pickupLocation": "Techno Edge",
  "dropoffLocation": "COM3-01-19",
  "note": "Chicken rice, less chilli"
}
```

Produced when the matching transition commits in Order (§P1.3 table); consumed by notification-service, which writes one notification per party in `parties[]` and pushes each over STOMP to that user's destination. Eleven event types exist, one record class + one fixture each: the request events `request.created/accepted/collected/courier-arrived/completed/cancelled/expired`, plus `request.submitted` and `request.rejected` for the saga, and the credit events `credit.reserved` and `credit.reservation-rejected`.

## §4 Duplicates and ordering — `Notif F2.1`

- **Repeated messages** are recognized by the unique `eventId`: the consumer inserts it in the **same transaction** as the notification row (D4); a redelivery hits the unique key and is acked without a second notification. The producer side may therefore be freely at-least-once (§P2.5's open table).
- **Does ordering matter?** Little, by design. Each event is a self-contained fact; the notification text does not depend on prior events. Out-of-order arrival (e.g. `collected` before `accepted` after a retry) produces notifications out of order but no wrong state — the Order DB, not the event stream, is the source of truth that the UI reads on click. The team **removed** per-entity sequencing (D19; D1's F2.4 retired with it) after deciding dedupe-only was sufficient. Within one queue RabbitMQ delivers FIFO per publisher channel anyway, so the normal path is ordered.

## §5 Failure scenarios and eventual consistency — `Notif F2.2 · F2.3`

- **Service saves but cannot publish** (the mentor's example): this is exactly §P2.5's (open) outbox-vs-reconciliation table — under either option the event is re-emitted later and the consumer's `eventId` dedupe makes the re-emission harmless; the system converges.
- **Consumer processing fails:** broker-native retry — the message dead-letters into a TTL retry queue and redelivers after 10 s, 3 attempts (D6); exhausted or unconvertible messages land in the **durable DLQ** (D7, D20–D21) for inspection and replay, rather than being lost or poisoning the consumer.
- **Delayed processing:** notifications arrive late but exactly once; nothing downstream depends on their timing (F1.4).

## §6 Observability and the demo — `Notif F2.3`

In place today: consumer logs per event (received/dispatched/deduped/dead-lettered), the RabbitMQ management UI (localhost:15672 — queue depths, retry/DLQ counts), and the DLQ itself as a durable record of exhausted retries (F2.3). The Credit Service logs one line per reserve, transfer and release with the request, the users, the amount and the outcome, and one per account it creates ([#169]). Demo (scripted in [D3-Demo-Script]): publish a fixture event twice from the management UI → one notification, second delivery deduped in the log; publish a malformed body → straight to DLQ on first rejection.

---

# Part 4 — Containerization

## §1 Container setup & Dockerfile strategy — `M7`

One container per service, built from a per-service Dockerfile; `order-service/Dockerfile` and `credit-service/Dockerfile` already exist as the standard template. Java services: **multi-stage** — `maven:3.9.11-eclipse-temurin-21` build stage (installs [foc-contracts] into the local Maven repo first, which is why the build context is the **repo root**), then a slim `eclipse-temurin:21-jre` runtime stage with just the fat jar. Web: `node:22.22-alpine` Vite build → static files served by `nginx:alpine` with SPA fallback; `VITE_*` service URLs are **build args** because Vite inlines them into the bundle.

Independent development/deployment: each service is its own compose unit with its own image, database and port — `docker compose up order-service order-db` runs one service alone; a change to one service rebuilds one image. The N2H plan rides the same property: N5's CI/CD builds per-service images, and every N2H lands inside an existing service's container (Part 5).

## §2 Pre-built infrastructure images (sources acknowledged)

| Component | Image (Docker Hub) | Custom Dockerfile? |
| --- | --- | --- |
| user/notification DBs | `postgres:17` (official) | no |
| supplier DB | `postgres:16` (official) | no |
| order/credit DBs | engine per §P1.1/§P2.1 (postgres official if confirmed) | no |
| Broker | `rabbitmq:4-management` (official; management UI included) | no |
| Local SMTP | `axllent/mailpit:v1.31` | no |

## §3 Dependencies, configuration, secrets

Reproducibility: Maven wrapper (`./mvnw`) pins the build tool; `pom.xml` pins dependency versions; `package-lock.json` + `npm ci` pin the web tree; base images are tag-pinned above. Any teammate reproduces the stack with `cp .env.example .env` + `docker compose up`.

Configuration enters containers as **environment variables** declared in `compose.yaml` and sourced from `.env`; [`.env.example`] documents every knob with placeholder values. Secrets (`JWT_SECRET`, SMTP credentials, `OWNER_SETUP_TOKEN`, DB passwords) exist only in the uncommitted `.env` — not in source, not baked into images (runtime env, not build args — the only build args are the public `VITE_*` URLs), and services log neither env dumps nor credentials.

## §4 Database initialization, schema, seed, persistence

- **Schema:** user-service runs **Flyway** migrations at startup (`V1__baseline.sql`…); notification-service uses JPA `ddl-auto: update`. **(open)** — what order/credit adopt:

|   | Flyway everywhere | Per-service choice stays |
| --- | --- | --- |
| Fresh-container init | deterministic, versioned | `update` derives from entities |
| Schema change on redeploy | explicit migration file, reviewable | implicit; never drops columns — dev volume resets documented in [notification README] |
| Repo state (factual) | user-service (newer decision, [#147]) | notification-service predates it |

- **Seed data:** supplier CSV seeder ([#102], skips rows already present) and the `USER_SEED_DEMO` demo-account seeder ([#155], off by default).
- **Persistence:** every DB and the broker mount a **named volume** — `docker compose stop/start/restart` keeps data; `recreate` keeps data (volume survives the container); only `docker compose down -v` destroys it. Mailpit is deliberately memory-only.

## §5 Networking, discovery, isolation

Inside the stack, services address each other by **compose DNS service name** (`http://credit-service:8080`) on the default network — no service registry needed at this scale. External vs internal: the browser-facing surfaces are published to the host; every published port binds **127.0.0.1 only** (the AGENTS.md port table: web 5173, user 8087, supplier 8086, notification 8085, RabbitMQ mgmt 15672, Mailpit 8025; order/credit claim the next free ports), so nothing is reachable from outside the machine.

> ✍️ Current dev convenience: DB ports are loopback-published. The earlier "no gateway — decided" posture was revisited with [#151]: PR [#176] (in review) unpublishes the four backend host ports and routes every browser call through the API gateway on `${GATEWAY_PORT:-8090}` (`docs/gateway.md`), so only web + gateway remain exposed. Full isolation of DBs/broker onto an internal-only network is still a compose-profile change; Credit's internal operations API (§P2.4) is the first consumer of that split. Owed before any non-local deployment (N5).

## §6 Startup order and resilience

Every service container declares `depends_on: condition: service_healthy` on its DB (and broker, where used), with healthchecks (`pg_isready`, `rabbitmq-diagnostics ping`) in `compose.yaml` — a service simply isn't started before its dependencies pass. If a dependency dies **later**, Spring fails the affected operations (connection errors surface as 5xx problem+json; the AMQP listener reconnects with backoff) and container `restart` policies bring dead containers back; the retry/DLQ topology absorbs the broker-side gap. One command reproduces the whole stack: `docker compose up -d --build`.

## §7 CI/CD considerations

There is no `.github/` pipeline yet — the mandatory scope (local compose deployment) is met; CI/CD is deliberately the N5 nice-to-have ([#48], Kwey): per-service build+test workflows first (the per-service Dockerfiles and Testcontainers suites are already shaped for it — matrix build per folder), image publishing and cloud deploy after. Design consequence already visible: every service builds from the repo root context and tests skip cleanly when Docker is absent, so the same commands run in any runner.

---

# Part 5 — Nice-to-have features

## §1 Selection and value — `N1–N7`

| N2H | Problem it addresses | Value to FoC | Owner |
| --- | --- | --- | --- |
| **N1 Ratings** [#44] | trust between strangers exchanging favours | reputation signal on public profiles; report path for bad actors | Leong |
| **N2 Request history** [#45] | past requests invisible once terminal | history as requester & courier, filterable by status/date | Ryan |
| **N4 Centralized logging** [#47] | per-container logs are siloed | one queryable record (3-month window) for admins/debugging | Aung |
| **N5 Cloud deployment & CI/CD** [#48] | manual local-only deploy | automated build/test/deploy; cloud target; K8s stretch | Kwey |
| *(fifth, open)* N3 disputes [#46] / N6 chat [#19] / N7 admin dashboard [#28] | — | — | **Alastair (pick owed)** |

> ✍️ Team decision owed: Alastair's N2H. Factual notes per candidate: **N7** has a head start — the web admin dashboard scaffold exists ([#113], merged) and N7.1.1 integrates with Credit's history as an `ADMIN_ADJUSTMENT` entry type; **N3** touches Order + Credit (admin redistributes a disputed request's credits — natural extension of §P2.4's internal API); **N6** is the heaviest (new chat storage + fan-out), though the STOMP channel from [#67] gives it a transport.

## §2 Design & integration sketches

- **N1 Ratings** — new `ratings` table keyed by (requestId, raterId); write allowed only for the request's two parties after COMPLETED (relationship check reuses §P1.5's pattern); public profile (User F8.1.1) aggregates star average; report form writes a flagged row for admin review.
- **N2 Request history** — no new service: §P1.4's `GET /requests/mine?state=&from=&to=` over the existing table (terminal states included), plus Credit's history API (F4.1.2) for the money view; web gets the order-history screen from the D1 wireframes.
- **N4 Centralized logging** — containers already log to stdout; aggregate via a log shipper container into one store with a 3-month retention purge (same `@Scheduled` purge pattern as notification retention D9); admin-only query endpoint (N4.4).
- **N5 Cloud/CI-CD** — GitHub Actions: per-service matrix (build, test incl. Testcontainers, image build); push images; compose-based cloud target first, K8s (N5.4) stretch. Feeds Part 4 §7.
- **Fifth feature** — sketch recorded once the owner picks it.

## §3 Responsibility & completion plan

Each member owns one core service's D3 work **plus** one N2H (table at the top of this page); N2H implementation lands after the Order/Credit cores are demoable, matching the D1 Gantt (N2H sprints weeks 9–12). The allocation table at the top is the document of record for the final presentation requirement ("document this information and present it during the final presentation").

---

# Demo script (15 min)

Full runnable walkthrough: **[D3-Demo-Script]** (same shape as D2's — curl against the live stack, UI stopped where it proves backend enforcement). Rubric → what to show:

| # | Rubric | Show |
| --- | --- | --- |
| 1 | P1 DB & schema | request table live; one row per state; the (open)→decided comparison outcomes |
| 2 | P1 state machine | full happy path create→accept→collect→arrive→complete with balances before/after |
| 3 | P1 authz | self-accept 403 · unrelated-user update 403 · admin read-only — via curl, web stopped |
| 4 | P1 concurrency | two concurrent accepts → one 200, one 409 (scripted parallel curl) |
| 5 | P2 allocation | new user's first balance read creates the account with 5 credits; a second read allocates nothing (idempotent) |
| 6 | P2 reserve/transfer/release | create (reserve) → cancel (release) → re-create → complete (transfer); duplicate complete → no second payment |
| 7 | P3 async | event in management UI; duplicate publish deduped; malformed → DLQ; STOMP push ≤5 s |
| 8 | P4 | `docker compose up -d --build` from clean; stop a DB mid-demo → healthcheck + recovery |
| 9 | P5 | N2H table + owners |

# Testing

- Per-service: `./mvnw test` (install [foc-contracts] first: `cd foc-contracts && ./mvnw install`). Integration tests use **Testcontainers** (Postgres, RabbitMQ) and skip cleanly without Docker — the pattern order/credit inherit.
- Contract fixtures in [foc-contracts] are the canonical payloads; consumer tests already replay them — Order's producer tests must emit byte-compatible JSON.
- Stack audit: `docker compose up -d --build` then the [D3-Demo-Script] top to bottom; every call prints its HTTP status.

# Open items

1. **Decisions owed (team), each with its table above:** Order DB engine (§P1.1) · snapshot vs reference (§P1.2) · single-winner mechanism (§P1.6) · account closure (§P2.5) · migration standardization (§P4.4) · Alastair's N2H (§P5.1).
2. **Hygiene:** assign the Order/Credit issues on GitHub · internal-vs-external network split before N5's cloud deploy (§P4.5).
3. **Carried from D2:** logout denylist [#90]/[#151] — now in review as PR [#176] (API gateway + Redis denylist) · recovery/reset [#94] · notification REST [#66] + web STOMP client [#67] (both are D3-adjacent: the ≤5 s NFR demo needs #67).
4. **Prepared answers if probed:** why a gateway now (revisited with [#151]: stateless JWTs made logout unenforceable without per-service denylist checks; the gateway rejects revoked tokens platform-wide — decisions G1–G10, `docs/gateway.md`, PR [#176]) · why credit moved from sync calls to an event-driven saga (§P3.1, [credit-service.md] D7) · NFR1.2 email-hashing inconsistency (D2 carry-over).

*Drafted 2026-10-09 ahead of the Week 10 session; refresh the status flowchart and strike "(open)" markers as the team decides. Diffs live on the PRs. Credit content realigned with [credit-service.md] on 2026-10-10 (Ryan), and on 2026-10-11 for [#169], whose design-doc changes are on the `feat/credit-operations` branch until it merges; the [D3-Demo-Script] steps for provisioning and the 422 on insufficient balance still describe the earlier synchronous design.*

[#12]: https://github.com/AY2627S1-CS3219-P23/foc/issues/12
[#13]: https://github.com/AY2627S1-CS3219-P23/foc/issues/13
[#14]: https://github.com/AY2627S1-CS3219-P23/foc/issues/14
[#16]: https://github.com/AY2627S1-CS3219-P23/foc/issues/16
[#17]: https://github.com/AY2627S1-CS3219-P23/foc/issues/17
[#18]: https://github.com/AY2627S1-CS3219-P23/foc/issues/18
[#19]: https://github.com/AY2627S1-CS3219-P23/foc/issues/19
[#20]: https://github.com/AY2627S1-CS3219-P23/foc/issues/20
[#21]: https://github.com/AY2627S1-CS3219-P23/foc/issues/21
[#23]: https://github.com/AY2627S1-CS3219-P23/foc/issues/23
[#24]: https://github.com/AY2627S1-CS3219-P23/foc/issues/24
[#25]: https://github.com/AY2627S1-CS3219-P23/foc/issues/25
[#26]: https://github.com/AY2627S1-CS3219-P23/foc/issues/26
[#27]: https://github.com/AY2627S1-CS3219-P23/foc/issues/27
[#28]: https://github.com/AY2627S1-CS3219-P23/foc/issues/28
[#29]: https://github.com/AY2627S1-CS3219-P23/foc/issues/29
[#30]: https://github.com/AY2627S1-CS3219-P23/foc/issues/30
[#36]: https://github.com/AY2627S1-CS3219-P23/foc/issues/36
[#37]: https://github.com/AY2627S1-CS3219-P23/foc/issues/37
[#38]: https://github.com/AY2627S1-CS3219-P23/foc/issues/38
[#39]: https://github.com/AY2627S1-CS3219-P23/foc/issues/39
[#41]: https://github.com/AY2627S1-CS3219-P23/foc/issues/41
[#44]: https://github.com/AY2627S1-CS3219-P23/foc/issues/44
[#45]: https://github.com/AY2627S1-CS3219-P23/foc/issues/45
[#46]: https://github.com/AY2627S1-CS3219-P23/foc/issues/46
[#47]: https://github.com/AY2627S1-CS3219-P23/foc/issues/47
[#48]: https://github.com/AY2627S1-CS3219-P23/foc/issues/48
[#54]: https://github.com/AY2627S1-CS3219-P23/foc/issues/54
[#55]: https://github.com/AY2627S1-CS3219-P23/foc/issues/55
[#66]: https://github.com/AY2627S1-CS3219-P23/foc/issues/66
[#67]: https://github.com/AY2627S1-CS3219-P23/foc/issues/67
[#90]: https://github.com/AY2627S1-CS3219-P23/foc/issues/90
[#94]: https://github.com/AY2627S1-CS3219-P23/foc/issues/94
[#98]: https://github.com/AY2627S1-CS3219-P23/foc/issues/98
[#102]: https://github.com/AY2627S1-CS3219-P23/foc/issues/102
[#109]: https://github.com/AY2627S1-CS3219-P23/foc/issues/109
[#112]: https://github.com/AY2627S1-CS3219-P23/foc/issues/112
[#113]: https://github.com/AY2627S1-CS3219-P23/foc/issues/113
[#114]: https://github.com/AY2627S1-CS3219-P23/foc/issues/114
[#115]: https://github.com/AY2627S1-CS3219-P23/foc/issues/115
[#116]: https://github.com/AY2627S1-CS3219-P23/foc/issues/116
[#117]: https://github.com/AY2627S1-CS3219-P23/foc/issues/117
[#135]: https://github.com/AY2627S1-CS3219-P23/foc/pull/135
[#137]: https://github.com/AY2627S1-CS3219-P23/foc/issues/137
[#138]: https://github.com/AY2627S1-CS3219-P23/foc/issues/138
[#147]: https://github.com/AY2627S1-CS3219-P23/foc/issues/147
[#151]: https://github.com/AY2627S1-CS3219-P23/foc/issues/151
[#176]: https://github.com/AY2627S1-CS3219-P23/foc/pull/176
[#154]: https://github.com/AY2627S1-CS3219-P23/foc/issues/154
[#155]: https://github.com/AY2627S1-CS3219-P23/foc/pull/155
[#163]: https://github.com/AY2627S1-CS3219-P23/foc/pull/163
[#169]: https://github.com/AY2627S1-CS3219-P23/foc/issues/169
[#166]: https://github.com/AY2627S1-CS3219-P23/foc/pull/166
[#168]: https://github.com/AY2627S1-CS3219-P23/foc/pull/168
[architecture.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/architecture.md
[credit-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/credit-service.md
[notification-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/notification-service.md
[supplier-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/supplier-service.md
[user-service README]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/user-service/README.md
[notification README]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/notification-service/README.md
[foc-contracts]: https://github.com/AY2627S1-CS3219-P23/foc/tree/main/foc-contracts
[`.env.example`]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/.env.example
[README]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/README.md
[D3-Demo-Script]: D3-Demo-Script
