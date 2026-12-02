# Seams failure-mode catalog

Integrations fail in predictable ways. Use this catalog to:
- pick **tests** (Build mode: cover every row that applies to the integration),
- write the **runbook** (one entry per row that applies),
- spot **gaps** (Audit mode: a row with no detection is a blind spot).

## Inbound (events the provider sends us)

| # | Failure mode | How it shows up | Detect | Prevent / handle | Recover | Test |
|---|---|---|---|---|---|---|
| I1 | Event never arrives | Our state is stuck ("authorized" for 3 days) | Absence or stalled-lifecycle alert (OBS-4); reconciliation drift | Polling or reconciliation fallback (REL-5) | Reconcile or fetch-back; ask the provider to resend, with ledger evidence | Simulate a dropped event, then run reconciliation |
| I2 | Duplicate delivery | Double credit, double email | Dedupe counter metric | Unique (provider, event_id) + idempotent handler (REL-3) | Compensate the duplicate effects; fix the dedupe key | Deliver the same event twice → same state |
| I3 | Out-of-order delivery | State regresses (`settled` → `pending`) | State-regression counter | Version or timestamp check, or re-fetch (REL-4) | Re-fetch the current state | Deliver v2 then v1 → state stays v2 |
| I4 | Forged or replayed event | Activity with no provider-side record | Signature-rejection metric spike | Signature + timestamp window + dedupe (SEC-1, SEC-2) | Rotate the secret; audit the affected entities | Bad signature → 401; old timestamp → 401; valid → 200 |
| I5 | Our endpoint is down or slow during a burst | Provider retries, then gives up or disables the webhook | 5xx/latency on the ingest route; provider dashboard | Tiny, separately deployed HA ingestion (REL-1, REL-2) | Ask the provider to redeliver; reconcile the window | Load-test ingestion; kill the worker → events still accepted |
| I6 | Processing fails after the ack | Event in the inbox, never applied | DLQ depth or inbox age alert | Retries + DLQ (REL-9) | Fix, then replay from the inbox (OPS-3) | Make the handler throw → message lands in the DLQ; replay → applied |
| I7 | Schema drift or unknown value | Parse errors; new status not handled | Validation-failure / unknown-value metric | Schema validation + explicit unknown handling (SEC-5, ARCH-2) | Add the mapping; replay the DLQ | Unknown status → DLQ, not success |
| I8 | Webhook silently deregistered (provider-side change, expired endpoint config) | Total silence | Zero-volume alert (OBS-4) | Check webhook registration at startup or on a schedule | Re-register; reconcile the gap | Synthetic event in production (TEST-3) |
| I9 | Oversized or malicious payload | Memory spikes, parse bombs | Payload-size metric | Size limit before parsing; safe parser (SEC-5) | – | 10 MB body → 413 |

## Outbound (calls we make)

| # | Failure mode | How it shows up | Detect | Prevent / handle | Recover | Test |
|---|---|---|---|---|---|---|
| O1 | Timeout with unknown outcome | We think it failed; the provider executed it | Timeout rate; reconciliation drift | Idempotency keys; timeout = unknown (REL-6, REL-7) | Look up by idempotency key or reference | Server applies the request then hangs → client looks it up, no double write |
| O2 | Provider 5xx or outage | Errors, latency | Error rate per provider; status page feed (OBS-6) | Backoff + jitter; circuit breaker; degraded mode (REL-10, ARCH-5) | Drain the queued work after recovery | Fake returns 503 → retries then a clean failure; breaker opens |
| O3 | Rate limited (429) | Throttled calls, cascading delays | 429 counter | Client-side throttle; honor `Retry-After`; queue (ARCH-3) | Smooth the backlog | Fake returns 429 with `Retry-After` → client waits |
| O4 | Request rejected (4xx validation) | Permanent failure | 4xx by error code | Validate before sending; map errors (ARCH-2) | Fix the data; re-send through the outbox | Fake returns 422 → no retry, domain error raised |
| O5 | Dual write: DB committed, call lost (or the reverse) | Our state and theirs disagree | Reconciliation drift | Transactional outbox (REL-8) | Reconcile; re-send from the outbox | Crash after commit → relay still sends |
| O6 | Credentials expired or revoked | Sudden 401/403 on every call | Auth-error alert; expiry calendar (DOC-6) | Expiry monitoring; rotation runbook (SEC-4) | Rotate; replay the failed work | Fake returns 401 → alert path, no retry storm |
| O7 | Slow provider exhausts our resources | Our own latency spikes, thread pools full | Pool saturation metrics | Timeouts; bulkheads (REL-10) | Breaker opens; shed load | Fake sleeps 60 s → caller bounded by the timeout |
| O8 | Breaking API change or deprecation | New errors after the provider's release date | Error-rate shift; changelog feed (OBS-6) | Pinned version (LIFE-1); deprecation calendar (LIFE-2) | Upgrade behind a flag (LIFE-3) | Contract tests against fresh fixtures (TEST-5) |

## Cross-cutting

| # | Failure mode | Detect | Prevent / handle | Recover |
|---|---|---|---|---|
| X1 | General drift (out of sync for any reason) | Reconciliation job (OPS-2) | All of the above | Documented resync procedure; support tool (OPS-4) |
| X2 | Personal data leaked through logs or payload archives | Log scanning; review | Redaction allowlist (SEC-6, PRIV-6) | Purge; incident process; notify if required |
| X3 | Sandbox ≠ production behaviour | Production-only failures right after launch | Documented differences (TEST-2); production verification (TEST-3) | Record in DOC-4; add a fixture |
| X4 | Nobody knows how it works | Slow incident response | Doc + runbook + onboarding (DOC, OPS-6) | Update after the incident (OPS-7) |
