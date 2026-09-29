<!--
  AI-assisted (CS3219 AI Usage Policy disclosure):
  Tool: Claude Code (Fable 5), 2026-09-29.
  Scope: migrated the team's D2 design doc from Lark ("FoC D2 Design
  Doc", frozen at this migration) into this wiki page and refreshed
  every section against the pull-request record (#118-#150, open and
  closed) and the code on main + PR #150's branch. Every decision
  recorded here was made by the team in the cited PR/issue (decision
  changelog below names each source); the tool made no design
  decisions - it transcribed them and marked what changed.
  2026-09-29: audited against CS3219-Instructions-MilestoneD2.pdf on the
  team's request - added the rubric-coverage table and the
  justification passages the rubric asks for (DB choices, role
  rationale, token-based auth, update validation), transcribing
  reasoning already recorded in the cited PRs/docs.
  Reviewed by: Leong Wei Zhi (at wiki publish).
-->

# Technical Solution — D2 Design — User & Supplier Services

> ℹ️ Migrated from Lark on 2026-09-29. The Lark original ("FoC D2 Design Doc") is frozen; this wiki page is the version of record. It reflects the PR record through [#150] and the code as of `main` + the [#150] branch.

## Background

- **GitHub issues:** implementation — User [#84]–[#97], Supplier [#102] [#106] [#133], web [#108]–[#113] · requirements — User #1–#9/#32–#35, Supplier #10–#11/#36–#37, UI #43
- **Design docs:** [architecture.md] · [supplier-service.md] · [notification-service.md]
- **Figma:** [wireframes] (19 snapshots — directional, not spec)
- **Requirements:** the eleven D2 questions — Part 1 §1–§6 (User), Part 2 §1–§5 (Supplier)
- **Participants:**
    - **User Service owner:** Kwey Xiu Xi (@xiuxikwey) · admin/owner/profiles: Ryan (@Sinnez1)
    - **Supplier Service owner:** Alastair Tan Choon Wei (@alastair-tan-cw) · schema/seed: Kho Khant (@Ko-Khan)
    - **Frontend:** per-domain owners ([web/AGENTS.md])
    - **Author/scribe:** Leong Wei Zhi (@LeongWZ)
- **References:** CS3219-Instructions-MilestoneD2.pdf · D1 document · [AGENTS.md] · [credit-service.md]

## Overview

Design answers to the eleven D2 questions, as **built** — this revision replaces the pre-implementation plan with the shipped design plus what each PR changed. D2: Week 7, 20–30 min live demo, one service near-complete (User), the other significant progress (Supplier).

```mermaid
timeline
    Week 5–6 : D1 plan — build User + Supplier : nothing shipped for either
    Recess (2026-09-20) : notification-service + foc-contracts done : wireframes + supplier seed CSV : graded services at 0%
    Week 7 (now, 2026-09-29) : user-service auth, admin, owner, profiles, purge merged : supplier seed + browse/search/filter merged : in review — OTP email (#150), supplier JWT gate (#143), profile screens (#149)
```

```mermaid
flowchart LR
    subgraph B["Merged"]
        UA["user-service: signup · login+lockout ·<br/>JWT + filter chain · owner setup ·<br/>admin · profiles · soft delete + purge"]
        SA["supplier-service: schema + CSV seed ·<br/>list/search/filter/paging + distance sort"]
        WA["web: shell · auth pages · suppliers ·<br/>admin dashboard"]
    end
    subgraph R["In review"]
        OTP["#150 OTP email (signup 202→verify)"]
        GATE["#143 supplier JWT gate"]
        PROF["#149 profile screens"]
    end
    subgraph O["Open / blocked"]
        CRUD["supplier CRUD writes — blocked on D5<br/>(hard vs soft delete)"]
        LOGOUT["logout + jti denylist — deferred"]
        UPD["#92 account update · #94 recovery/reset"]
    end
    classDef ok fill:#1a7f37,color:#ffffff
    classDef rev fill:#9a6700,color:#ffffff
    classDef gap fill:#cf222e,color:#ffffff
    class UA,SA,WA ok
    class OTP,GATE,PROF rev
    class CRUD,LOGOUT,UPD gap
```

## Rubric coverage (CS3219-Instructions-MilestoneD2.pdf)

Target split: **User near-complete** (P1.1–P1.6) · **Supplier significant progress** (P2.1–P2.4). Logout is *not* a rubric item — its deferral ([#90]) only needs stating in the demo.

| Rubric | Asks for | Where | Ready? |
| --- | --- | --- | --- |
| P1.1 role design | roles + why each + capabilities, kept updated | Part 1 §1 | ✅ |
| P1.2 DB + schema | justified choice · concrete schema · credential storage | §2 | ✅ |
| P1.3 authN/authZ | approach + RBAC enforcement + live demo | §3 | ✅ ([#150] in review changes the signup demo to 202→verify) |
| P1.4 integration w/ Supplier | cross-service RBAC evidence | §4 | 🔄 needs [#143] merged |
| P1.5 profile management | update validation/protection · protected fields | §5 | ✅ protected fields live · update flows design-only ([#92]) |
| P1.6 role lifecycle | first admin · promotion · edge cases | §6 | ✅ |
| P2.1 DB + schema | justified choice · schema · supplier metadata | Part 2 §1 | ✅ |
| P2.2 query patterns & API | key queries · endpoints · denied requests | §2 | ✅ reads · denial handling with [#143] |
| P2.3 backend CRUD | working CRUD via APIs, UI-independent | §3 | ⛔ writes blocked on **D5** — decide + implement before demo |
| P2.4 E2E integration | full flow, role-differentiated access | §4 | 🔄 [#143] |
| P2.5 responsive UI | all workflows · live data · both widths | §5 | ✅ browse side · create/edit/delete UI present, backend 405s (D5) |

## Decision changelog since the Lark version (2026-09-20 → 2026-09-29)

| Was (Lark doc) | Now | Where / who |
| --- | --- | --- |
| OTP email provider TBD | **Gmail SMTP**, Mailpit container as local SMTP target | [#88]/[#150] — Leong Wei Zhi, options Q&A |
| Signup-OTP timing TBD | **Insert-after-verify**: email-keyed `pending_signups`; signup 202 → verify → 201 | [#150] |
| `otps` table (user FK + purpose enum) | Removed — `pending_signups` now; `pending_email_changes` planned for [#92] | [#150] |
| Login failures non-revealing | **Reversed — errors name the cause**; lockout is 429 + `Retry-After` | [#146]/[#148] — Leong Wei Zhi, options Q&A |
| First-admin setup at zero admins; exactly one owner; owner Week 11 | Token-gated `POST /auth/setup-owner`, repeatable until token expiry — **multiple OWNERs allowed**, shipped now | [#126]/[#132] (issue [#97]) |
| Roles USER/ADMIN in JWT | **USER/ADMIN/OWNER** in DB enum, tokens, and both filter chains | [#130]/[#141]/[#144] |
| Logout denylists `jti` | **Deferred** — `jti` minted, never checked; no `/auth/logout` route; tokens die by 1 h `exp` | [#144] team decision |
| `POST /auth/recover` route | **Login itself recovers** a soft-deleted account within 30 days | [#141] |
| Sole-admin guard (promote replacement first) | **Dropped** — zero admins allowed; OWNER is the backstop | [#135] |
| Supplier `zone` column + Building→zone map | **Zone feature dropped**; no `zone` anywhere | [#134], [supplier-service.md] D4 retired 2026-09-27 |
| Supplier capacity 100 000 | **1 000** (NFR2.1 revised); D7: no indexes needed at that size | [supplier-service.md] 2026-09-27 |
| Supplier list `?name=` | `?search=` + `lat`/`lng` **distance ordering**; extra `GET /suppliers/categories` | [#134] (issue [#133]) |
| `DELETE /users/me` OTP-confirmed | **No re-auth** — bearer token + frontend confirm dialog | [#136], options Q&A |
| Web: react-router planned | [#118] closed as over-scoped (TanStack) → **react-router v8 plain route table, no query lib** [#123]; duplicate `react-router-dom` dropped [#142] | [#118]/[#123]/[#142] |

## Architecture

```mermaid
flowchart LR
    SPA(["Web SPA — React 19 + react-router v8<br/>nginx :5173 · JWT in apiFetch"])

    subgraph US["user-service :8087 (Spring Boot)"]
        USC["REST /auth /users<br/>Spring Security filter chain<br/>JwtIssuer — HS256: sub, role, jti, exp 1 h<br/>BCrypt (passwords and OTP codes)<br/>scheduler: purge daily 03:00"]
    end
    subgraph SS["supplier-service :8086 (Spring Boot)"]
        SSC["REST /suppliers<br/>paged list · Haversine distance sort<br/>CSV seeder<br/>JWT gate + ROLE_ADMIN writes — #143 in review"]
    end

    UDB[("user-db<br/>postgres:17 · :5435")]
    SDB[("supplier-db<br/>postgres:16 · :5434")]
    MAIL[["SMTP — Mailpit :1025 (dev, UI :8025)<br/>Gmail SMTP via .env (real)"]]

    SPA -->|"REST/JSON · accounts, auth, profiles, admin"| USC
    SPA -->|"REST/JSON · supplier browse + manage"| SSC
    USC --- UDB
    SSC --- SDB
    USC ==>|"OTP email"| MAIL
```

**Sign-up × Credit Service** — unchanged: the system architecture routes sign-up through the Credit Service for 5 starting credits; `credit-service/` is still a stub, so sign-up **doesn't call it yet** (chosen at D2 planning; provision arrives with the credit service).

> ℹ️ notification-service, foc-contracts, rabbitmq and notification-db remain in the tree and compose. [#128] proposed tearing them out for a staged re-implementation and was **closed without merging**. Only notification-service depends on foc-contracts — user- and supplier-service carry their own local `JwtVerifier` copies.

# Part 1 — User Service

## §1 Role design

Requester/courier stay **modes of `USER`**, not roles — one account does both without re-login.

| Role | Problem it solves | Obtained | Can do |
| --- | --- | --- | --- |
| **USER** (default) | the same student both requests and delivers favours — modelling requester/courier as *roles* would force dual accounts or re-login to switch sides | sign-up ([#87]/[#88]) | both modes · manage own account · own profile · public profiles · unpermitted actions → 403 problem+json |
| **ADMIN** | day-to-day governance — moderating accounts and curating supplier data in-app, with no developer involvement per action | promotion: `PATCH /users/{id}` `{"role":"ADMIN"}` | everything a user can, plus: list/search users · remove accounts (soft delete) · promote/demote (never to/from OWNER) · supplier CRUD (once [#143] + writes land) |
| **OWNER** | administers the administrators — a trust anchor admins cannot demote or remove, so a rogue/compromised admin can't decapitate the platform, and a zero-admin state stays recoverable | `POST /auth/setup-owner` + `X-Setup-Token`, until `OWNER_SETUP_TOKEN_EXPIRES_AT` | admin-equivalent · not modifiable/removable by admins (403) · **multiple owners allowed** ([#132]) |

Where the permissions apply: the JWT `role` claim travels with every request, so one role spans all services — user-service enforces ADMIN/OWNER on its admin routes ([#144]), supplier-service enforces ADMIN on writes ([#143]); order/credit services will read the same claim.

> 🔴 Changed from the plan: owner shipped **now** (not Week 11), "first-admin setup at zero admins" became the token-gated owner setup, and the one-owner limit was removed ([#132]). Open question from [#135]: with multiple owners, does OWNER deletion still need transfer-first semantics?

## §2 Database & schema

**PostgreSQL 17** (settled when user-db was wired into compose, [#85]/[#130]), Spring Data JPA (`ddl-auto: update`), bigint identity keys.

**Why relational/PostgreSQL:** user data is rigidly structured with integrity rules the engine should own — unique email/username that must span soft-deleted rows, a CHECK-constrained role enum, FK'd token tables — and the flows are transactional multi-row updates (verify → insert, lockout counters with optimistic locking, dependents-first purge). Query patterns are exact-match lookups on the unique keys plus one paged/sorted admin search (`JpaSpecificationExecutor`) — classic relational shape, nothing document-flexible. Capacity (User NFR2, 60 000 accounts) is orders of magnitude below a single Postgres instance's comfort zone, so no sharding/NoSQL scaling story is needed; postgres:17 also matches notification-db — one engine to operate, seed and test (Testcontainers) across services.

```mermaid
erDiagram
    users {
        bigint id PK
        text email UK "eXXXXXXX at u.nus.edu only"
        text username UK "3-30 chars A-Za-z0-9_"
        text password_hash "BCrypt"
        text role "USER or ADMIN or OWNER - STRING enum, Hibernate CHECK"
        int failed_login_attempts "lockout counter"
        timestamptz locked_until "null = unlocked"
        timestamptz created_at
        timestamptz deleted_at "null = active - soft delete"
        bigint version "optimistic lock, added in PR 135 review"
    }
    pending_signups {
        bigint id PK
        text email UK "no users row until verified"
        text username "not unique - first verify wins"
        text password_hash "BCrypt at signup time"
        text code_hash "BCrypt-hashed 6-digit OTP"
        timestamptz expires_at "OTP_TTL, 10 min"
        int attempts "OTP_MAX_ATTEMPTS, 5"
    }
    account_tokens {
        bigint id PK
        bigint user_id FK
        text token_hash
        text kind "PASSWORD_RESET or RECOVERY"
        timestamptz expires_at
    }
    token_denylist {
        text jti PK
        timestamptz expires_at
    }
    users ||--o{ account_tokens : "has"
```

- **Credential storage:** only BCrypt hashes ever persist — passwords and OTP codes through the same `BCryptPasswordEncoder` bean; future recovery/reset tokens as `token_hash`; `JWT_SECRET` lives in env (`.env`, never committed), never in the DB; codes and secrets never logged.
- ~~`otps` (user FK, `purpose` SIGNUP/EMAIL_CHANGE)~~ → **`pending_signups`**, keyed by email — with insert-after-verify there is no user row to reference ([#150]). Email change ([#92]) gets its own `pending_email_changes` table. Repeating `POST /auth/signup` **renews** the pending row with a fresh code — that *is* the resend; no separate route.
- **`account_tokens`** — schema only; recovery/password-reset endpoints are [#94].
- **`token_denylist`** — schema only; logout ([#90]) deferred, `jti` minted but never checked.
- **Soft delete = reuse block:** `deleted_at` reserves email/username for 30 days with **no extra code** — the unique indexes span all rows (pinned by tests, [#136]). Recovery: **logging in** within the window clears `deleted_at` ([#141]).
- **Purge:** `AccountPurgeScheduler`, cron `USER_PURGE_CRON` (default `0 0 3 * * *`), `USER_RETENTION_DAYS` (30). One transaction, dependents-first bulk deletes — chosen over `ON DELETE CASCADE` because `ddl-auto: update` won't alter existing constraints ([#136]). The daily run also sweeps expired `pending_signups` ([#150]).

```mermaid
stateDiagram-v2
    [*] --> Pending: POST /auth/signup (202)
    Pending --> Active: verify OTP (201, users row inserted)
    Pending --> [*]: expiry / 5 wrong codes / purge sweep
    Active --> Deleted: DELETE /users/me · admin DELETE /users/id
    Deleted --> Active: login within 30 d
    Deleted --> [*]: purge, daily 03:00 past day 30
```

**Logout revocation** — deferred ([#144]): a leaked token stays valid up to its 1 h `exp`. The comparison (denylist-in-service vs shared revocation state vs short-TTL+refresh vs revocation events) stays open for [#90]; `token_denylist` and the `JWT_REFRESH_TOKEN_TTL` env slot are ready for whichever wins.

**Lockout representation** — counters on `users` (as planned): `MAX_FAILED_ATTEMPTS = 5`, `LOCKOUT = 15 min` — constants in `AuthService`, not config keys; cleared on success.

## §3 Authentication & authorization

Token-based: `JwtIssuer` mints an HS256 JWT on login with the shared `JWT_SECRET` (≥ 32 bytes or startup fails, `MIN_SECRET_BYTES`); every service verifies locally — no gateway, no identity provider. **Why this approach:** self-contained claims fit the microservice split — each service authorizes from the token alone (stateless, zero per-request calls to user-service, no shared session store), RBAC is reading `role` off a verified signature, and a third-party IdP would add an external dependency for what one signing key covers. Accepted trade-off: claims can go stale for up to the 1 h `exp` (see §6).

| Claim | Value |
| --- | --- |
| `sub` | platform user id (numeric — enforced at verify) |
| `role` | `USER` / `ADMIN` / `OWNER` |
| `jti` | random UUID — denylist key *when* [#90] lands |
| `iat` / `exp` | issue time / +1 h (`JWT_ACCESS_TOKEN_TTL`) |

**Filter chain** ([#144], `SecurityConfig.securityFilterChain`): stateless, CSRF off, CORS from `WEB_ALLOWED_ORIGIN`; `JwtAuthenticationFilter` skips `/auth/**` (except the future `/auth/logout`) and `/actuator/health`. `JwtVerifier` enforces: HS256 exactly · `exp` present and unexpired · numeric `sub` · known `role`. URL rules: `/users` writes and list → `hasAnyRole("ADMIN","OWNER")`, fail-closed `anyRequest().authenticated()`. Errors: problem+json 401 (`WWW-Authenticate: Bearer`) / 403.

**Login errors — reversed decision** ([#146]/[#148], supersedes [#89]'s non-revealing failures; rationale: the lockout countdown reveals account existence anyway, and sign-up's "already taken" 400s did too; timing-decoy BCrypt calls removed):

| Case | Status | Body `detail` |
| --- | --- | --- |
| Unknown account (incl. deleted past the 30-day window) | 401 | "No account found for that username or email." |
| Wrong password, attempts left | 401 | "Incorrect password. *N* attempts remaining before your account is temporarily locked." |
| Lock-tripping attempt, or while locked | **429** + `Retry-After` | "Your account is locked due to too many failed login attempts. Try again in *M* minutes." (from the lock's own end, rounded up) |
| Concurrent-race loser | 401 | "Incorrect password." (no tally) |

> ✍️ Known, decided divergence: `login.png` still shows one generic error box — wireframes are directional; no Figma re-export.

**Sign-up — insert-after-verify** ([#150], in review; changes [#141]'s interim direct-insert 201 → **202 + verify step**, a breaking change the SPA absorbs in the same PR):

```mermaid
sequenceDiagram
    actor Student
    participant SPA as Web SPA
    participant US as user-service
    participant DB as user-db
    participant SMTP as Mailpit / Gmail SMTP

    Student->>SPA: email, username, password
    SPA->>US: POST /auth/signup
    US->>US: domain, password policy, uniqueness
    alt invalid
        US-->>SPA: 400 problem+json, all exact reasons
    else valid
        US->>DB: upsert pending_signups (BCrypt password + code)
        US->>SMTP: 6-digit code
        US-->>SPA: 202 { email, expiresInSeconds }
        Student->>SPA: enter code
        SPA->>US: POST /auth/signup/verify { email, code }
        US->>DB: insert users row
        US-->>SPA: 201 UserResponse
    end
```

**OTP mechanics** (`OtpService` / `OtpEmailSender` → `SmtpOtpEmailSender`):

| Rule | Value |
| --- | --- |
| Code | 6-digit zero-padded `SecureRandom`, **BCrypt-hashed** (10⁶ space falls to offline brute force under a plain digest), never logged |
| TTL / attempts | `OTP_TTL` 10 m · `OTP_MAX_ATTEMPTS` 5 — 5th wrong code → **429**, pending signup discarded |
| Wrong / expired code | 400 (counts an attempt) / 400 "sign up again" |
| Unknown email at verify | answers exactly like a wrong code, same BCrypt cost |
| Mail failure | **502**, pending row rolled back — SMTP timeouts 5 s connect / 10 s read+write so a stalled endpoint can't pin request threads; actuator mail health indicator disabled |

**Email provider** (chosen: **Gmail SMTP + Mailpit** — Leong Wei Zhi via options Q&A, [#88]/[#150]; over a transactional-email API and AWS SES — no new account/SDK, `spring-boot-starter-mail` only):

| | Default (compose) | Real delivery (.env only, no compose edits) |
| --- | --- | --- |
| Target | `mailpit` container (`axllent/mailpit:v1.31`), SMTP :1025, inbox UI **http://localhost:8025** | `smtp.gmail.com:587`, Gmail app password (2FA) |
| Keys | `MAIL_HOST`/`MAIL_PORT`/`MAIL_SMTP_AUTH=false`/`MAIL_SMTP_STARTTLS=false`, `MAIL_FROM=no-reply@foc.local`, empty credentials | same keys flipped; `MAIL_FROM` = the Gmail username |

**Route surface as shipped:**

| Route | Purpose | Access | Status |
| --- | --- | --- | --- |
| `POST /auth/setup-owner` | mint an OWNER; `X-Setup-Token` header; 503 token unset (fails closed) · 403 wrong/expired · constant-time compare · pg advisory lock | token holder | ✅ [#126]/[#132] |
| `POST /auth/signup` → `POST /auth/signup/verify` | 202 pending + email code → 201 account; repeat signup = resend | public | ✅ [#141] · reworked in [#150] (review) |
| `POST /auth/login` | `{usernameOrEmail, password}` → `{accessToken, tokenType, expiresIn}`; recovers soft-deleted ≤ 30 d | public | ✅ [#141]/[#148] |
| `GET /users/me` · `DELETE /users/me` | own profile (id, username, email, role, createdAt) · soft delete, no re-auth | bearer | ✅ [#131]/[#136] |
| `GET /users/{id}` | public profile — **username only** (`PublicProfileResponse`) | bearer | ✅ [#131] |
| `GET /users?search=&role=&sort=&page=&size=` · `PATCH /users/{id}` · `DELETE /users/{id}` | list/search/sort (soft-deleted excluded; sizes 20/50/100, default 100) · role change, never OWNER · remove (self → 403, "use DELETE /users/me") | ADMIN/OWNER | ✅ [#135] |
| `POST /auth/logout` | denylist current `jti` | bearer | ⏸ deferred ([#90]) |
| `PATCH /users/me` + OTP flows | account update | bearer | [#92] open — contract proposed in [#149]'s `profileApi.ts` |
| password reset / recovery | via `account_tokens` | public | [#94] open |

## §4 Integration with the Supplier Service

Same token, verified independently — supplier-service reads `role` from the claim, **no runtime call to user-service**. Each service keeps a **local copy of `JwtVerifier`** (user-service `foc.user.security`; supplier copy arrives in [#143]; pattern mirrors notification-service) rather than a foc-contracts dependency. Verify enforces: HS256 exactly · signature · `exp` · numeric `sub` · known `role`.

```mermaid
sequenceDiagram
    actor A as ADMIN account
    actor U as USER account
    participant SPA as Web SPA
    participant US as user-service
    participant SS as supplier-service

    A->>SPA: login
    SPA->>US: POST /auth/login
    US-->>SPA: JWT { sub, role: ADMIN, jti } · 1 h
    SPA->>SS: POST /suppliers (Bearer)
    SS->>SS: verify secret locally, read role
    SS-->>SPA: 201 (once CRUD writes exist)

    U->>SPA: login
    US-->>SPA: JWT { sub, role: USER, jti }
    SPA->>SS: POST /suppliers (Bearer)
    SS-->>SPA: 403 problem+json
```

> 🔴 Until [#143] merges, supplier-service on `main` is **ungated** (CORS config only — any caller passes). [#143] adds `JwtAuthenticationFilter` + `SecurityConfig`: `GET /suppliers*` any authenticated user; **every other method `ROLE_ADMIN`, fail-closed**. Note: OWNER tokens do *not* pass supplier writes as specced there — only ADMIN.

## §5 User profile management

- Shipped: `GET /users/me` (credit balance deliberately **not** included — the web calls credit-service directly, per [architecture.md]); `GET /users/{id}` username-only; `DELETE /users/me` with **no password/OTP re-check** — the frontend confirm dialog is the confirmation (options Q&A, [#136]).
- Account update ([#92]) still open — the validation design stands: updates are re-validated **like sign-up** (same `AccountRules`: domain, username shape, password policy, uniqueness re-check against all rows incl. soft-deleted), gated by an **OTP sent to the existing email** before any change lands, a **new email additionally confirmed by its own OTP** (`pending_email_changes` table, mirroring `pending_signups`), and password changes double-entered + policy re-checked. [#149] (review) ships the screens against a mocked, *proposed* contract: `POST /users/me/otp` · `PATCH /users/me` (OTP in body) · `POST /users/me/password`.
- **Protected fields** — allow-list DTOs (unchanged decision, already live in sign-up: a `role` in the request body has no field to land in and is ignored):

| | Allow-list DTOs (chosen) | Reject if present | Ignore silently |
| --- | --- | --- | --- |
| Protected fields in request shape | absent | possible | possible |
| Tampering surfaced | n/a — not expressible | 400 | no |

## §6 Role lifecycle & administration

```mermaid
flowchart LR
    T["OWNER_SETUP_TOKEN + OWNER_SETUP_TOKEN_EXPIRES_AT<br/>(ISO-8601; malformed → startup failure)"]
        -->|"X-Setup-Token header<br/>constant-time compare · advisory lock<br/>valid until expiry, repeatable"| O["OWNER via POST /auth/setup-owner"]
    O -->|"PATCH /users/{id} role: ADMIN"| PR2["USER → ADMIN"]
    PR2 -->|"demote"| DM["ADMIN → USER"]
    O -.->|"admins cannot touch OWNER accounts (403)"| PR2
```

- Setup calls are audit-logged (userId, email, remoteAddr — never the token). Token checked **before** expiry, so only token-holders learn the expiry state.
- **Scenario 1, admin self-demotion:** allowed — the sole-admin guard was **dropped** ([#135]); zero admins is acceptable because OWNER remains the backstop.
- **Scenario 2, sole admin self-removal:** `DELETE /users/me` works for admins; the admin route refuses self-removal (403).
- **Scenario 3, admin removes an account:** soft delete, same path as self-deletion (`User.softDelete`) — 30-day block + recovery-by-login + day-31 purge. Unchanged.
- Stale-claim caveat (accepted): a demoted/removed user's JWT stays valid up to 1 h — revisit with [#90].

> ✍️ Open ([#135]): post-token-expiry, a zero-admin state has no self-service recovery unless an OWNER survives — and whether OWNER deletion needs transfer-first now that multiple owners exist.

# Part 2 — Supplier Service

## §1 Database & schema

**PostgreSQL 16**, JPA — as shipped in [#125]/[#129] (table names capitalized in the entities; join uses `@MapsId`, sharing the supplier PK).

**Why relational/PostgreSQL** ([supplier-service.md] D1): supplier metadata is fixed and structured — the CSV's typed columns (times, coordinates), not flexible content — with one genuinely relational shape, the many-to-many categories join (D3). The query patterns are SQL-native: escaped-`LIKE` name search, category join filtering, paging/sorting, and coordinate math (the Haversine ordering runs *in* the database). At NFR2.1's 1 000-supplier capacity a sequential scan clears the 5 s bound without indexes (D7), so no scaling pressure argues for anything else; same engine family as the other services' DBs.

**Supplier metadata** (rubric: name, type, location): `name` · categories (CSV `Type`, slash-split into the join table) · location as `building`/`floor`/`location_description` + precise `latitude`/`longitude` (distance sort now, Order F8.1's 1 km check later) · opening hours · image URL · admin-editable description. Name, category and location are exactly the queried fields (§2).

```mermaid
erDiagram
    Suppliers {
        bigint id PK
        text name "NOT NULL - searched via escaped LIKE"
        text category "raw CSV Type cell, kept beside the join table"
        text building "CSV Building"
        text floor "CSV Floor"
        text location_description "CSV Location Description"
        double latitude "distance sort now, Order F8.1 later"
        double longitude
        time starting_time "CSV 0900hrs via opencsv CsvDate HHmm'hrs'"
        time closing_time
        text image_url "blob URLs rewritten to raw.githubusercontent at response time"
        text supplier_description "seeded empty, admin-filled later"
        text status "pre-added, unused - awaiting D5"
    }
    SupplierCategories {
        bigint id PK "shares the supplier PK via MapsId"
        text category PK "slash-split Type values"
    }
    Suppliers ||--o{ SupplierCategories : "categorised as"
```

- **No `zone` column** — feature dropped 2026-09-27 ([supplier-service.md] D4 retired); the Building→zone map task is dead.
- `status` awaits **D5 (open team decision): hard vs soft supplier delete** — F1.1.3 reads as hard delete, but hard-deleting a supplier referenced by orders breaks order history. **Blocks the CRUD write endpoints.**
- **Seeder:** `SuppliersSeeder` (`CommandLineRunner`, runs when `count() == 0`), opencsv 5.9 — reads the classpath copy `src/main/resources/csv/supplier-seed-data.csv` (course copy stays at `data/csv/`); `Type` slash-split into one `SupplierCategories` row per value (`Food/Coffee` → two rows).

## §2 Query patterns & API design

| Route | Purpose | Access |
| --- | --- | --- |
| `GET /suppliers?search=&category=&lat=&lng=&page=&size=&sort=` | browse / search-by-name / filter / page + sort, all params optional; no match → 200 empty page | any authenticated user (after [#143]; **open on `main` today**) |
| `GET /suppliers/categories` | distinct categories for the filter dropdown (so it isn't narrowed by current results) | same |
| `POST /suppliers` · `PUT /suppliers/{id}` · `DELETE /suppliers/{id}` | admin CRUD | ⛔ **not implemented — blocked on D5**; UI exists ([#127]), writes 405 today |

- Defaults: `@PageableDefault(size = 20, sort = "name", direction = ASC)`. Sort allow-list `{name, id}`, anything else → 400 (`InvalidSortException`).
- **Distance ordering** ([#134], team decision 2026-09-27): when both `lat` and `lng` are present, results order by Haversine distance — native SQL `6371000 * acos(…)` with `LEAST`/`GREATEST` clamping, category filter via `EXISTS`; the frontend's `"distance"` sort sentinel never reaches Spring Data. Without coordinates: name-alphabetical.
- No `GET /suppliers/{id}` — the detail panel reads from the list payload.
- Denied requests (post-[#143]) → RFC 9457 problem+json, e.g. 403 with `detail` carrying the you-lack-permission message; 401 for missing/invalid tokens.
- Capacity/performance: 1 000 suppliers (NFR2.1, revised from 100 000), no indexes needed — sequential scan clears the 5 s bound even for the leading-wildcard `LIKE` (D7). Listing cache stays a Week-11 item (NFR1.1.1).

## §3 CRUD independent of the UI

Backend-only demoable with curl while the UI is stopped — see Testing below. No `.http`/curl collection is committed yet (demo-prep task, open).

## §4 End-to-end integration

Covered by Part 1 §4: login → Bearer call → local verify → role check, admin and non-admin outcomes diverging — live once [#143] merges.

## §5 Responsive supplier-management UI

Shipped: `/suppliers` with search (300 ms debounce on admin), category filter, pagination, detail modal, empty state, and admin create/edit/delete modals ([#127], pagination [#134]) — live API only, no mocks. Role-gating of admin controls (decode `role` from the JWT, display-only) replaces the temporary `IS_ADMIN = true` in [#143]. Desktop `NavBar` / mobile bottom `TabBar` via Tailwind breakpoints.

> ✍️ `suppliers.png` still shows the dropped zone filter — wireframes are directional ([web/AGENTS.md]).

# Part 3 — Web SPA shell decisions

- [#118] (TanStack Router codegen + TanStack Query) closed as over-scoped → [#123]: **react-router v8 data router, plain route table** (`src/routes/index.tsx`), **no query library** — each owner picks their own data tools; shared `apiFetch` wrapper only.
- [#139] shipped the user screens plus a stray Node `user-auth/` server (dummy JWT, :8081) → deleted in [#141] when auth moved into user-service; [#142] dropped the duplicate `react-router-dom` v6 it had reintroduced (broke fresh installs), restyled `/login`–`/register` to the wireframes, and wired the JWT into `apiFetch` (`AuthProvider`/`setTokenSource`; session in localStorage `"user"`).
- Routes: `/` · `/login` · `/register` (OTP boxes) · protected `/suppliers`, `/admin` (· `/profile` with [#149]) · `*` 404. Per-service `VITE_*_SERVICE_URL` — browser calls each service directly, no gateway. Dev mocks behind `VITE_MOCK_ADMIN_API` / `VITE_MOCK_PROFILE_API`.

# Task allocation (status, 2026-09-29)

**user-service**

| Task | Status | Owner |
| --- | --- | --- |
| Scaffold · db infra + schema | ✅ [#120] [#130] | Wei Zhi |
| Sign-up + verify | ✅ [#141] → 🔄 rework [#150] | Xiu Xi, Ryan / Wei Zhi |
| OTP email sending | 🔄 [#150] | Wei Zhi |
| Login + lockout (+ error detail) | ✅ [#141] [#148] | Xiu Xi / Wei Zhi |
| JWT minting · filter chain | ✅ [#141] [#144] | Xiu Xi, Ryan |
| Account update flows | [#92] open | Xiu Xi |
| Soft delete + purge | ✅ [#136] | Wei Zhi |
| Recovery + password reset | login-recovers ✅ [#141]; tokens [#94] open | Wei Zhi |
| Profiles · admin · owner setup | ✅ [#131] [#135] [#126]/[#132] | Ryan |
| Tests | ✅ per PR — 213 on the [#150] branch | all |

**supplier-service**

| Task | Status | Owner |
| --- | --- | --- |
| Scaffold · db + schema · CSV seed | ✅ [#125] [#129] | Kho Khant |
| Building→zone map | ❌ dropped with the zone feature | — |
| List/search/filter/paging + distance | ✅ [#134] | Alastair |
| CRUD writes | ⛔ blocked on D5 | Alastair |
| JWT verification + role gate | 🔄 [#143] | Alastair |
| Tests | unit only — the native distance query has no repository test | Alastair/Kho Khant |

**web**

| Task | Status | Owner |
| --- | --- | --- |
| Scaffold + shell | ✅ [#123] | Wei Zhi |
| Auth/session screens | ✅ [#139] [#141] [#142] | Xiu Xi |
| Suppliers page + admin modals | ✅ [#127] [#134] | Kho Khant, Alastair |
| Admin user management | ✅ [#140] | Ryan |
| Profile screens | 🔄 [#149] | Wei Zhi |
| Responsive pass | shipped per-page; final sweep before demo | everyone |

**Demo prep** (all open): seed demo accounts (owner via setup token + a USER) · meaningful demo suppliers beyond the CSV · curl/`.http` collection for API-only steps — Wei Zhi.

# Demo script (20–30 min)

| # | Rubric | Show |
| --- | --- | --- |
| 1 | P1.1 | role matrix + live USER/ADMIN/OWNER accounts |
| 2 | P1.2 | user-db schema; a BCrypt-hashed row; `pending_signups` during a live sign-up |
| 3 | P1.3 | login → decoded JWT (`sub`, `role`, `jti`, `exp`); endpoint with/without token. 🔴 logout is deferred ([#90]) — say so; tokens die by 1 h expiry |
| 4 | P1.6 | `setup-owner` with `X-Setup-Token` → promote an admin in-app → demote; admins-can't-touch-OWNER refusal |
| 5 | P1.5 | update carrying `role` has no effect — allow-list DTO |
| 6 | P2.1–3 | supplier list/search/filter/page via curl with the UI stopped; seeded rows per the CSV mapping. 🔴 writes pending D5 — state it |
| 7 | P1.4 + P2.4 | admin vs user token against supplier-service (after [#143]): 2xx vs 403 problem+json |
| 8 | P2.5 | supplier pages desktop + mobile widths, live data |
| 9 | wrap | diagrams + "why" answers from the deciders |

# Testing

Per-service:

```bash
(cd user-service && ./mvnw test)      # needs Docker: PostgresTestContainer
                                      # (@ServiceConnection, postgres:17) — no
                                      # auto-skip, unlike notification-service
(cd supplier-service && ./mvnw test)  # unit tests only, no infra needed
(cd web && npm test)                  # vitest
```

Full stack (foc-contracts install only needed for notification-service):

```bash
cp .env.example .env   # set: JWT_SECRET (≥32 bytes), OWNER_SETUP_TOKEN,
                       # OWNER_SETUP_TOKEN_EXPIRES_AT (ISO-8601), DB passwords
docker compose up --build user-service supplier-service web mailpit
```

Manual walk-through:

```bash
# 1. Mint an owner
curl -i -X POST localhost:8087/auth/setup-owner \
  -H "X-Setup-Token: $OWNER_SETUP_TOKEN" -H "Content-Type: application/json" \
  -d '{"email":"e1234567@u.nus.edu","username":"owner_1","password":"<10-50, upper+lower+digit>"}'

# 2. Sign up (202) — read the 6-digit code at http://localhost:8025 (Mailpit)
curl -i -X POST localhost:8087/auth/signup -H "Content-Type: application/json" \
  -d '{"email":"e7654321@u.nus.edu","username":"student_1","password":"..."}'
curl -i -X POST localhost:8087/auth/signup/verify -H "Content-Type: application/json" \
  -d '{"email":"e7654321@u.nus.edu","code":"123456"}'          # → 201

# 3. Login → JWT; browse suppliers
curl -s -X POST localhost:8087/auth/login -H "Content-Type: application/json" \
  -d '{"usernameOrEmail":"student_1","password":"..."}'         # → accessToken
curl -s "localhost:8086/suppliers?search=coffee&page=0&size=20" \
  -H "Authorization: Bearer $TOKEN"    # Bearer required once #143 merges
```

Health: `GET :8087/actuator/health` / `:8086/actuator/health`. SMTP outage cannot fail health (mail indicator disabled) — a signup during one returns 502.

# Follow Up

- Merge the in-review trio: [#143] (supplier gate), [#149] (profile screens), [#150] (OTP email).
- **D5** supplier hard-vs-soft delete — team decision, blocks CRUD writes ([#106]).
- [#90] logout + `jti` denylist (revocation-scope comparison still open) · [#92] account update (`pending_email_changes`; contract proposed in [#149]) · [#94] recovery/password-reset tokens.
- Owner lifecycle open question from [#135]: transfer-before-delete with multiple owners; zero-admin recovery after the setup token expires.
- Repository test for the native Haversine query; `.http` demo collection; deleted-users visibility in the admin list ([#140] open question, overlaps [#94]).
- Wireframe drift (decided, docs-only): login error copy, zone filter in `suppliers.png`.
- Refresh this page after each merged PR.

# Pull requests

D2 record: [#120] [#123] [#125] [#126] [#127] [#129] [#130] [#131] [#132] [#134] [#135] [#136] [#139] [#140] [#141] [#142] [#144] [#148] merged · [#143] [#149] [#150] in review · [#118] [#128] closed unmerged. Diffs live on the PRs — this page records the decisions.

[#84]: https://github.com/AY2627S1-CS3219-P23/foc/issues/84
[#85]: https://github.com/AY2627S1-CS3219-P23/foc/issues/85
[#87]: https://github.com/AY2627S1-CS3219-P23/foc/issues/87
[#88]: https://github.com/AY2627S1-CS3219-P23/foc/issues/88
[#89]: https://github.com/AY2627S1-CS3219-P23/foc/issues/89
[#90]: https://github.com/AY2627S1-CS3219-P23/foc/issues/90
[#92]: https://github.com/AY2627S1-CS3219-P23/foc/issues/92
[#94]: https://github.com/AY2627S1-CS3219-P23/foc/issues/94
[#97]: https://github.com/AY2627S1-CS3219-P23/foc/issues/97
[#102]: https://github.com/AY2627S1-CS3219-P23/foc/issues/102
[#106]: https://github.com/AY2627S1-CS3219-P23/foc/issues/106
[#108]: https://github.com/AY2627S1-CS3219-P23/foc/issues/108
[#113]: https://github.com/AY2627S1-CS3219-P23/foc/issues/113
[#118]: https://github.com/AY2627S1-CS3219-P23/foc/issues/118
[#120]: https://github.com/AY2627S1-CS3219-P23/foc/issues/120
[#123]: https://github.com/AY2627S1-CS3219-P23/foc/issues/123
[#125]: https://github.com/AY2627S1-CS3219-P23/foc/issues/125
[#126]: https://github.com/AY2627S1-CS3219-P23/foc/issues/126
[#127]: https://github.com/AY2627S1-CS3219-P23/foc/issues/127
[#128]: https://github.com/AY2627S1-CS3219-P23/foc/issues/128
[#129]: https://github.com/AY2627S1-CS3219-P23/foc/issues/129
[#130]: https://github.com/AY2627S1-CS3219-P23/foc/issues/130
[#131]: https://github.com/AY2627S1-CS3219-P23/foc/issues/131
[#132]: https://github.com/AY2627S1-CS3219-P23/foc/issues/132
[#133]: https://github.com/AY2627S1-CS3219-P23/foc/issues/133
[#134]: https://github.com/AY2627S1-CS3219-P23/foc/issues/134
[#135]: https://github.com/AY2627S1-CS3219-P23/foc/issues/135
[#136]: https://github.com/AY2627S1-CS3219-P23/foc/issues/136
[#139]: https://github.com/AY2627S1-CS3219-P23/foc/issues/139
[#140]: https://github.com/AY2627S1-CS3219-P23/foc/issues/140
[#141]: https://github.com/AY2627S1-CS3219-P23/foc/issues/141
[#142]: https://github.com/AY2627S1-CS3219-P23/foc/issues/142
[#143]: https://github.com/AY2627S1-CS3219-P23/foc/issues/143
[#144]: https://github.com/AY2627S1-CS3219-P23/foc/issues/144
[#146]: https://github.com/AY2627S1-CS3219-P23/foc/issues/146
[#148]: https://github.com/AY2627S1-CS3219-P23/foc/issues/148
[#149]: https://github.com/AY2627S1-CS3219-P23/foc/issues/149
[#150]: https://github.com/AY2627S1-CS3219-P23/foc/issues/150
[architecture.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/architecture.md
[supplier-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/supplier-service.md
[notification-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/notification-service.md
[credit-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/credit-service.md
[AGENTS.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/AGENTS.md
[web/AGENTS.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/web/AGENTS.md
[wireframes]: https://github.com/AY2627S1-CS3219-P23/foc/tree/main/web/docs/wireframes
