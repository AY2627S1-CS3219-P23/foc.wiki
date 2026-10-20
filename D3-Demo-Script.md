<!--
  AI-assisted (CS3219 AI Usage Policy disclosure):
  Tool: Claude Code (Fable 5), 2026-10-09, Leong Wei Zhi.
  Scope: skeleton only — the step list mirrors the D3 design page's
  rubric mapping and the D2 demo script's conventions.
  Reviewed by: Leong Wei Zhi (at wiki publish).
  2026-10-20, Claude Code (Fable 5), Leong Wei Zhi: rewritten from the
  skeleton against the merged endpoints (order-service README is the
  contract of record; credit routes per docs/credit-service.md "Read
  API contract"): gateway base URLs, real request bodies, the
  implemented status codes (409 self-accept, 404 masking, PENDING
  saga wait), drop/expiries/notification steps added. Transcription of
  the implemented contracts; no design decisions by the tool.
  Reviewed by: Leong Wei Zhi (at wiki publish).
-->

# D3 Demo Script — curl walkthrough

Proves Order + Credit (and the async pipeline) work **without the UI** and that identity-and-relationship rules are backend-enforced. Same conventions as the [D2 script](D2-Demo-Script): run top to bottom, every call prints its HTTP status, stop the web container first. Since the gateway cutover ([#176]) everything goes through `localhost:${GATEWAY_PORT:-8090}` — the backends have no host ports, which is itself a demo point (step 0).

```bash
docker compose up -d --build   # full stack from clean (P4)
docker compose stop web        # backends keep running
```

Prereqs: `.env` set; two verified accounts (seeded via `USER_SEED_DEMO`, or sign up with the Mailpit OTP trick from the D2 script). `order-service/order-e2e.ps1` automates steps 3–11 as 11 PASS/FAIL checks if a scripted run is preferred.

```bash
#!/usr/bin/env bash
set -euo pipefail

GW=http://localhost:8090
USERS=$GW/api/user
ORDERS=$GW/api/order
CREDITS=$GW/api/credit
NOTIF=$GW/api/notification

j() { curl -s -w '\n%{http_code}\n' -H 'Content-Type: application/json' "$@"; }
token() { curl -s -H 'Content-Type: application/json' -X POST "$USERS/auth/login" \
  -d '{"usernameOrEmail":"'"$1"'","password":"'"$PASS"'"}' \
  | sed -E 's/.*"accessToken":"([^"]+)".*/\1/'; }
REQ_T=$(token demo_requester); COU_T=$(token demo_courier); ADM_T=$(token demo_admin)

### 0. Communication isolation (P4): the gateway is the only way in
curl -s -o /dev/null -m 2 -w 'direct user-service: %{http_code}\n' http://localhost:8087/users/me || echo "direct backend: unreachable (expected)"
j -H "Authorization: Bearer $REQ_T" "$USERS/users/me"          # same call via gateway → 200

### 1. Provisioning (P2): first balance read creates the account — 5 available, 0 reserved
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"      # {"available":5,"reserved":0,"total":5}
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"      # repeat → identical: idempotent, no second allocation

### 2. Create → saga reserve (P1/P2/P3): request starts PENDING, becomes CREATED on credit.reserved
j -X POST "$ORDERS/create" -H "Authorization: Bearer $REQ_T" \
  -d '{"supplierId":1,"supplierName":"Techno Edge","dropoffLocation":"COM3-01-19","item":"Chicken rice","creditAmount":3,"deadline":"2026-10-31T10:00:00Z"}'
sleep 2   # outbox poll + reservation + reply
j -H "Authorization: Bearer $REQ_T" "$ORDERS/requests/mine?role=requester"   # status CREATED
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"                    # available 2, reserved 3

### 3. Create-validation 400 (P1): one answer lists every problem at once
j -X POST "$ORDERS/create" -H "Authorization: Bearer $REQ_T" \
  -d '{"supplierId":1,"creditAmount":0,"deadline":"2020-01-01T00:00:00Z"}'   # 400: missing fields + amount + past deadline

### 4. Insufficient balance (P2, async — not a sync 422): reward > available → PENDING then REJECTED
j -X POST "$ORDERS/create" -H "Authorization: Bearer $REQ_T" \
  -d '{"supplierId":1,"supplierName":"Techno Edge","dropoffLocation":"COM3","item":"Feast","creditAmount":99,"deadline":"2026-10-31T10:00:00Z"}'
sleep 2; j -H "Authorization: Bearer $REQ_T" "$ORDERS/requests/mine?role=requester&state=REJECTED"

### 5. Self-accept blocked (P1 authz): requester's own token on accept → 409
j -X POST "$ORDERS/accept" -H "Authorization: Bearer $REQ_T" -d '{"requestId":1}'

### 6. Single-winner accept (P1 concurrency): two tokens in parallel → one 200, one 409 (@Version)
j -X POST "$ORDERS/accept" -H "Authorization: Bearer $COU_T" -d '{"requestId":1}' &
j -X POST "$ORDERS/accept" -H "Authorization: Bearer $ADM_T" -d '{"requestId":1}' &
wait

### 7. Wrong-person step masked (P1 authz): a non-participant's collect → 404, same as a nonexistent id
j -X POST "$ORDERS/collect" -H "Authorization: Bearer $ADM_T" -d '{"requestId":1}'    # 404 (no existence oracle)
j -H "Authorization: Bearer $ADM_T" "$ORDERS/requests/1"                              # but admin READ → 200 (oversight)

### 8. Happy path (P1/P2): collect → arrive → complete; transfer to the courier
j -X POST "$ORDERS/collect"  -H "Authorization: Bearer $COU_T" -d '{"requestId":1}'
j -X POST "$ORDERS/arrive"   -H "Authorization: Bearer $COU_T" -d '{"requestId":1}'
j -X POST "$ORDERS/complete" -H "Authorization: Bearer $REQ_T" -d '{"requestId":1}'
sleep 2
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"            # reserved back to 0, 3 spent
j -H "Authorization: Bearer $COU_T" "$CREDITS/credits/me"            # courier +3
j -H "Authorization: Bearer $COU_T" "$CREDITS/credits/me/expiries"   # the new 3-month lot
j -H "Authorization: Bearer $COU_T" "$CREDITS/credits/me/history"    # TRANSFER_IN row

### 9. Duplicate completion (P1/P2): repeat complete → 409; Credit record already TRANSFERRED → one payment ever
j -X POST "$ORDERS/complete" -H "Authorization: Bearer $REQ_T" -d '{"requestId":1}'

### 10. Cancel + release (P2): new request, requester cancels from CREATED → reserved returns to its lot
# create as in step 2 (id 3), sleep 2, then:
j -X POST "$ORDERS/cancel" -H "Authorization: Bearer $REQ_T" -d '{"requestId":3}'
sleep 2; j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"   # released; history shows RELEASE

### 11. Courier drop (P1): accept then drop → back to CREATED and relisted, reward STAYS held (request.dropped, not cancelled)
# create (id 4), accept with COU_T, then:
j -X POST "$ORDERS/drop" -H "Authorization: Bearer $COU_T" -d '{"requestId":4}'
j "$ORDERS/requests?state=CREATED" -H "Authorization: Bearer $COU_T"   # id 4 back in the open feed
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/me"              # reserved unchanged

### 12. Async workflow (P3): REST catch-up + live push + dedupe + DLQ
j -H "Authorization: Bearer $REQ_T" "$NOTIF/notifications/me?page=0&size=20"     # rows for every step above
j -H "Authorization: Bearer $REQ_T" "$NOTIF/notifications/me/unread-count"
# live: restart web, watch the bell + Notification Center update ≤5 s on a step;
# then in the RabbitMQ mgmt UI (localhost:15672) publish a contracts fixture twice
# → one notification, "deduped" in the notification-service log;
# publish a malformed body → straight to .dlq on first rejection.

### 13. Expiry (P1): create with a deadline just ahead → hidden from the open list immediately
### after the deadline, EXPIRED by the sweep (≤5 min), release in Credit; accept after deadline → 409

### 14. Admin views (P1/P2): role-gated, not masked
j -H "Authorization: Bearer $ADM_T" "$ORDERS/users/2/requests"        # 200
j -H "Authorization: Bearer $REQ_T" "$ORDERS/users/2/requests"        # 403
j -H "Authorization: Bearer $ADM_T" "$CREDITS/credits/admin/pool"     # pool, share preview, next run
j -H "Authorization: Bearer $REQ_T" "$CREDITS/credits/admin/pool"     # 403
```

Afterwards: `docker compose start web`, repeat the flow in the UI at desktop and mobile widths (order pages integrate in PR [#217]); `docker compose stop order-db` mid-demo shows healthcheck + recovery, and `docker compose stop credit-service` before a create shows the PENDING → 30 s sweep-cancel path (P4/P2 failure handling).

Notes

- Bodies and status codes are the merged contracts ([order-service README], [credit-service.md] "Read API contract", [notification-service.md] D24–D28); IDs in the steps assume a clean stack — read them from the `/mine` lists otherwise.
- RabbitMQ fixture payloads: copy from `foc-contracts/src/main/resources/contracts/*.example.json` (change `eventId` per publish — same `eventId` is exactly what dedupes).
- Keep the D2 script's Mailpit trick for any OTP step.

[#176]: https://github.com/AY2627S1-CS3219-P23/foc/pull/176
[#217]: https://github.com/AY2627S1-CS3219-P23/foc/pull/217
[order-service README]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/order-service/README.md
[credit-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/credit-service.md
[notification-service.md]: https://github.com/AY2627S1-CS3219-P23/foc/blob/main/docs/notification-service.md
