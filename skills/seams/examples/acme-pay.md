---
# Fictional example: "Acme Pay" is not a real provider.
provider: acme_pay
name: Acme Pay
purpose: Card payouts to merchants' bank cards
owner: payments-team
oncall: "#payments-oncall"
criticality: critical
maturity:
  current: L2
  target: L4
direction: [inbound, outbound]
api_version: "2025-06-01"
environments:
  sandbox: https://sandbox.api.acmepay.example
  production: https://api.acmepay.example
secrets:
  - name: ACME_PAY_API_KEY
    location: vault:secret/payments/acme_pay/{env}/api_key
    expires: never
  - name: ACME_PAY_WEBHOOK_SECRET
    location: vault:secret/payments/acme_pay/{env}/webhook_secret
    expires: never
  - name: ACME_PAY_MTLS_CERT
    location: vault:secret/payments/acme_pay/{env}/mtls
    expires: 2027-03-14
status_page: https://status.acmepay.example
docs: https://docs.acmepay.example/api
data_classes: [card_token, cardholder_name, payout_amount]
dpa_signed: yes
last_reviewed: 2026-11-20
---

# Acme Pay integration

Acme Pay executes card payouts for us. When a merchant withdraws their balance, we create
a payout at Acme Pay and learn the final result from webhooks. Merchant withdrawals stop
working if this integration is down.

## 1. How the provider's system works

| Provider object | Meaning | States | Our equivalent |
|---|---|---|---|
| `payout` | Money sent to a card | `created → processing → paid` / `failed` / `returned` | `Withdrawal` |
| `card_token` | Tokenized card (PAN never reaches us) | `active`, `expired` | `PayoutMethod.token` |

A `paid` payout can still become `returned` up to 30 days later (the card issuer rejected it).

## 2. How we integrate

**Direction:** both · **Auth:** API key + mTLS · **Inbound verification:** HMAC-SHA256 over
`timestamp.raw_body`, `Acme-Signature` header, 5-minute window.

```mermaid
sequenceDiagram
    participant W as Withdrawal service
    participant O as Outbox relay
    participant A as Acme Pay
    participant I as Ingest (separate deploy)
    W->>W: withdrawal=submitted + outbox row (1 tx)
    O->>A: POST /payouts (Idempotency-Key = withdrawal.id)
    A-->>O: 201 processing
    A--)I: webhook payout.paid / payout.failed / payout.returned
    I->>I: verify, persist to inbox, 200
    I--)W: queue: acme_pay.inbox
```

| Operation | Endpoint | Idempotent? / key | Timeout | Retries | Used by |
|---|---|---|---|---|---|
| Create payout | `POST /payouts` | key = withdrawal ID | 2 s / 10 s | 4 tries, full jitter | outbox relay |
| Get payout | `GET /payouts/{id}` | yes | 2 s / 5 s | 3 tries | consumer, reconciliation |
| List payouts | `GET /payouts?updated_since=` | yes | 2 s / 30 s | 3 tries | reconciliation |

| Event | Meaning for us | Handler | Ordering / dedupe key |
|---|---|---|---|
| `payout.paid` | Withdrawal completed | `AcmePayoutConsumer` | dedupe `event.id`; order by `payout.version` |
| `payout.failed` | Release funds back to balance | same | same |
| `payout.returned` | Re-credit balance, notify merchant | same | same |

| Field | Used for | Stored? | Classification |
|---|---|---|---|
| `payout.id` | link to withdrawal | yes | internal ID |
| `payout.status`, `version` | state machine | yes | – |
| `payout.failure_code` | merchant message | yes | – |
| `card.holder_name` | not used | **no** | personal data |

| Provider value | Our value | Notes |
|---|---|---|
| `processing` | `IN_PROGRESS` | |
| `paid` | `COMPLETED` | can still become `RETURNED` |
| `failed` | `FAILED` | release funds |
| `returned` | `RETURNED` | re-credit + notify |
| *(unknown)* | DLQ + alert | |

## 3. Behaviour the public docs leave out

| Date | Behaviour | Evidence | Impact / workaround |
|---|---|---|---|
| 2026-09-12 | `payout.paid` occasionally arrives **before** the `201` response to the create call | ledger corr `8f2c…`, ticket ACME-4411 | Consumer tolerates an unknown `payout.id` by looking it up through the idempotency key |
| 2026-07-03 | Sandbox never sends `payout.returned` | tested manually | Fixture-based test only; covered by TEST-3 synthetic check |
| 2026-05-20 | `updated_since` filter is inclusive and second-granular | Acme call 2026-05-20 | Reconciliation uses a 2-minute overlap |

## 4. Credentials

- **Where they live:** see frontmatter (Vault, per environment).
- **How to obtain:** Acme dashboard → Developers → API keys (requires two admins). mTLS cert via Acme support ticket.
- **Rotation:** Webhook secret supports two active secrets; rotate yearly (next due 2027-01). mTLS cert expires 2027-03-14 (calendar reminder set 30 days ahead).
- **Scopes:** `payouts:write`, `payouts:read`. No refunds or account scopes.

## 5. Contacts & vendor

| Role | Who / where |
|---|---|
| Internal owner | payments-team (`#payments`) |
| Provider technical contact | Solutions engineer via shared channel `#ext-acme-pay` |
| Provider support | support portal, 24/7 for P1, 4 h response |
| Escalation | Acme TAM → Acme head of support (see the vendor sheet) |

- **SLA:** 99.95% API availability · **Rate limits:** 100 req/s per key · **Cost:** per payout, plus a fee for returns · **Exit:** payouts are exportable as CSV; a second provider is planned behind `PayoutsGateway` (ARCH-1).

## 6. Reliability & observability

- Ingestion: `acme-ingest` service (separate deploy, 3 replicas) → `integration_inbox` table → `acme_pay.inbox` queue.
- Idempotency: unique `(provider, event_id)` on the inbox; `withdrawal.id` as the idempotency key outbound.
- DLQ: `acme_pay.inbox.dlq`; replay with `bin/integrations replay --provider acme_pay --dlq`.
- Ledger: `integration_ledger` (90-day retention).
- Absence alerts: fewer than 5 webhooks in 30 min during business hours; any withdrawal `IN_PROGRESS` for more than 2 h.
- Kill switch: `payouts.acme_pay.enabled`. When it's off, withdrawals queue as `SCHEDULED` and the UI shows "processing may be delayed".

## 7. Data privacy

Card data stays at Acme (we keep the token only). Raw webhook payloads are encrypted, with
`card.holder_name` stripped before storage and a 30-day retention. Acme is a processor
under the DPA (signed 2025-02). Erasure requests are forwarded through the Acme privacy API by
`PrivacyRequestJob`.

## 8. Testing

- **Local:** `docker compose up acme-fake`. Replay a webhook with `bin/integrations send-fixture acme_pay payout.paid`.
- **Staging:** Acme sandbox; card `4000…0077` simulates `failed`. Sandbox never sends `returned` (see section 3).
- **Production:** a synthetic €0.01 payout to an internal card every hour, alerting if it isn't `paid` within 15 min.

## 9. Lifecycle

| Item | Date | Owner |
|---|---|---|
| API `2024-01-01` sunset (we're on `2025-06-01`) | 2026-12-31 | n/a, already migrated |
| mTLS cert expiry | 2027-03-14 | payments on-call |

## 10. Provider contact log

| Date | With | Channel | What we learned / decided |
|---|---|---|---|
| 2026-09-15 | Acme SE | call | Early `paid` before `201` is "expected under load"; no fix planned |
| 2026-05-20 | Acme SE | call | `updated_since` semantics (see section 3) |

## 11. Open questions

- [ ] TODO(ask provider): is `payout.version` guaranteed to be monotonic across `returned`?

**Runbook:** `acme-pay-runbook.md` (not included in this example)
