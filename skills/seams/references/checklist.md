# Seams checklist

Each rule has an ID, a level (**M** = MUST, **S** = SHOULD) and a hint (→) on how to check
it in code or docs. The full rationale is in the project's MANIFESTO.md.

## DOC: Documentation
- [ ] **DOC-1 M** An integration doc lives in the repo next to the code. → `docs/integrations/<provider>.md` or similar exists and was updated in this change.
- [ ] **DOC-2 M** The doc describes how the provider's system works (objects, states, lifecycle). → There's a state diagram or table for the main objects.
- [ ] **DOC-3 M** The doc describes how we integrate (direction, flows, endpoints and events, the fields we depend on, auth, environments). → Compare it with the adapter code: every endpoint and event the code uses appears in the doc.
- [ ] **DOC-4 M** Behaviour the public docs leave out is recorded with a date and evidence. → Workarounds or special cases in the code (`# provider sends X twice`) have a matching entry.
- [ ] **DOC-5 S** Provider contact log (meetings, tickets, decisions).
- [ ] **DOC-6 M** Credentials: where they live and how to obtain and rotate them, plus expiry dates. Never the secret values. → Search the doc and repo for key-shaped strings.
- [ ] **DOC-7 M** Contacts: owner, provider technical contact, support channel, escalation, status page.

## OWN: Ownership & vendor
- [ ] **OWN-1 M** An owning team and on-call coverage.
- [ ] **OWN-2 M** Criticality is classified, which sets the target maturity level.
- [ ] **OWN-3 S** SLA, support hours, rate limits and quotas are written down.
- [ ] **OWN-4 S** The cost model is known; spend is monitored if pricing is usage-based.
- [ ] **OWN-5 S** Exit strategy and data export.

## SEC: Security
- [ ] **SEC-1 M** Inbound origin is verified: a signature over the raw body with a constant-time comparison, rejected if missing; otherwise mTLS, an allowlist plus a token, or fetch-back. → Verification happens before parsing; it uses `hmac.compare_digest`, `crypto.timingSafeEqual`, `MessageDigest.isEqual` or similar, never `==`.
- [ ] **SEC-2 M** Replay protection: a timestamp tolerance and event-ID deduplication.
- [ ] **SEC-3 M** Outbound requests use TLS with verification on; requests are signed where supported. → Search for `verify=False`, `rejectUnauthorized: false`, `InsecureSkipVerify`, trust-all managers.
- [ ] **SEC-4 M** Secrets live in a secret manager, separate per environment, with least privilege. S: rotation is tested and accepts two valid secrets during the overlap.
- [ ] **SEC-5 M** Payloads are untrusted: schema validation, size limits, no unsafe deserialization, SSRF guard on provider-supplied URLs.
- [ ] **SEC-6 M** No secrets, tokens, auth headers or sensitive identifiers in logs. → Check log statements near the client; are request and response dumped whole?
- [ ] **SEC-7 S** SDK versions are pinned and their upgrades reviewed.

## PRIV: Data privacy
- [ ] **PRIV-1 M** Only needed fields are stored, and a data map exists. → Compare the persisted columns with the fields the code actually reads.
- [ ] **PRIV-2 M** Sensitive data is encrypted at rest and in transit. S: provider tokens are kept instead of raw values.
- [ ] **PRIV-3 M** Retention is defined for data, raw payloads and logs. S: it's enforced by a job or TTL.
- [ ] **PRIV-4 M** The regulatory split is defined (us vs. the provider, DPA, sub-processors, residency).
- [ ] **PRIV-5 M** Data subject requests are forwarded to the provider through a documented procedure.
- [ ] **PRIV-6 M** The ledger, raw payload store and logs are redacted, encrypted and expired too.

## REL: Reliability & delivery
- [ ] **REL-1 M** Ingest first: authenticate, persist the raw event, ack with 2xx, process asynchronously. → The handler body is verify + insert + enqueue + return, with no business logic and no outbound calls.
- [ ] **REL-2 S** Ingestion is highly available and deployed independently of the main app.
- [ ] **REL-3 M** At-least-once delivery: idempotent processing backed by a unique constraint on (provider, event_id) or a natural key. → Look for the constraint in the migrations, not just an `if exists` check.
- [ ] **REL-4 M** Out-of-order delivery: no state regression (version or timestamp check, or a re-fetch).
- [ ] **REL-5 M** Missing events: reconciliation or polling backs up critical flows.
- [ ] **REL-6 M** Outbound calls have connect and read timeouts, bounded retries only on retryable errors, backoff with jitter, and idempotency keys on writes. → Look at the client construction: is a timeout set? Are 4xx errors retried (wrong)?
- [ ] **REL-7 M** Timeout = unknown: the outcome is looked up before retrying or compensating.
- [ ] **REL-8 M** Fire-and-forget goes through a queue. S: DB change + side effect uses the transactional outbox, not a dual write. → Look for `db.commit(); client.send()` in one request with no outbox.
- [ ] **REL-9 M** A monitored, replayable dead-letter queue; nothing is dropped silently. → Look for `except: pass`, `catch {}`, or log-and-continue in consumers.
- [ ] **REL-10 S** Circuit breaker and bulkhead per provider.

## OBS: Observability
- [ ] **OBS-1 M** A generic integration ledger records every inbound and outbound interaction.
- [ ] **OBS-2 M** Correlation IDs propagate end to end; provider request IDs are logged.
- [ ] **OBS-3 M** Per-integration metrics: rate, errors by class, latency percentiles, inbound volume, lag, retries, 429s, DLQ depth.
- [ ] **OBS-4 M** Alerts on absence: low volume, a missed heartbeat, a stalled lifecycle.
- [ ] **OBS-5 M** Alerts are actionable and link to the runbook.
- [ ] **OBS-6 S** Provider status page, changelog and deprecations are routed to the owner.
- [ ] **OBS-7 S** Ledger retention is long enough to settle disputes with evidence.

## ARCH: Architecture & scalability
- [ ] **ARCH-1 M** Anti-corruption layer: provider types don't leak past the adapter. → Search for SDK imports outside the adapter package.
- [ ] **ARCH-2 M** Statuses and errors are mapped explicitly; unknown values are handled deliberately. → Look for a `default`/`else` branch that returns success, or a missing exhaustive match.
- [ ] **ARCH-3 M** Rate limits: client-side throttling and honoring `Retry-After`. S: backpressure and bulk endpoints.
- [ ] **ARCH-4 S** A kill switch (flag) per integration, plus failover where it applies.
- [ ] **ARCH-5 S** A degraded mode is defined for while the provider is down.
- [ ] **ARCH-6 M** URLs, timeouts, limits and the API version are configured per environment, not hard-coded.

## TEST: Testability
- [ ] **TEST-1 M** Testable locally without the real provider (fake or recorded fixtures); inbound events can be replayed.
- [ ] **TEST-2 M** Dev/staging is wired to the sandbox; differences from production are documented.
- [ ] **TEST-3 M** There's a known, safe way to verify in production (smoke check, synthetic transactions).
- [ ] **TEST-4 M** Unhappy paths are tested (see failure-modes.md).
- [ ] **TEST-5 S** Contract tests against fixtures; the fixtures get refreshed.
- [ ] **TEST-6 M** An idempotency test: the same event twice gives the same state.

## LIFE: Change & lifecycle
- [ ] **LIFE-1 M** The API version is pinned explicitly and recorded in the doc.
- [ ] **LIFE-2 S** A deprecation calendar with owners.
- [ ] **LIFE-3 S** Rollout behind a flag, gradual, with a tested rollback.
- [ ] **LIFE-4 S** Shadow or dual runs for version and provider migrations.
- [ ] **LIFE-5 M** An offboarding procedure (revoke, deregister, request deletion, archive).

## OPS: Troubleshooting & recovery
- [ ] **OPS-1 M** A runbook with failure modes → symptoms → diagnosis → resolution.
- [ ] **OPS-2 M** A reconciliation procedure. S: a scheduled drift-detection job for critical integrations.
- [ ] **OPS-3 M** Replay tooling for inbound and outbound.
- [ ] **OPS-4 S** Audited support tools (lookup, resync, replay) that don't need DB access.
- [ ] **OPS-5 M** How to contact provider support, and what information to include.
- [ ] **OPS-6 S** Onboarding for engineers and non-engineers.
- [ ] **OPS-7 M** The runbook and the undocumented-behaviour list are updated after every incident.

## Maturity levels

| Level | Name | Requires |
|---|---|---|
| L0 | Connected | Works on the happy path |
| L1 | Safe & documented | DOC-1…7, OWN-1, OWN-2, SEC-1…6, PRIV-1…2, REL-6 timeouts |
| L2 | Observable | L1 + OBS-1…5, ARCH-2, TEST-1, TEST-2 |
| L3 | Recoverable | L2 + REL-1, REL-3…5, REL-7…9, OPS-1…3, OPS-5, TEST-3, TEST-4, TEST-6 |
| L4 | Resilient | L3 + REL-2, REL-10, ARCH-1, ARCH-3…5, OPS-4, LIFE-1…3, TEST-5 |

Minimum before production: `critical` → L3 (L4 within a quarter) · `important` → L2 · `low` → L1.
