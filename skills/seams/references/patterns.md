# Seams reference patterns

Language-neutral designs. The code is Python-flavoured pseudocode: adapt it to the
project's stack and **prefer the project's existing utilities** over copying these.

## Contents
1. Webhook ingestion (ingest first, process later)
2. Signature verification
3. Idempotent, order-safe consumer
4. Outbound client wrapper
5. Transactional outbox
6. Integration ledger schema
7. Reconciliation job
8. Adapter / anti-corruption layer
9. Status mapping with unknown values

---

## 1. Webhook ingestion (REL-1, REL-2, SEC-1, SEC-2)

```
POST /webhooks/{provider}
  raw = request.body_bytes()                   # read raw bytes BEFORE any JSON parsing
  if len(raw) > MAX_BODY: return 413
  if not verify_signature(provider, request.headers, raw):   # section 2
      metrics.inc("webhook.rejected", provider, reason="signature")
      return 401                               # don't reveal which check failed
  event_id = extract_event_id(provider, request.headers, raw)  # minimal parse only
  inserted = inbox.insert_if_absent(            # unique (provider, event_id)
      provider, event_id, received_at=now(), raw=encrypt(redact_optional(raw)),
      correlation_id=new_id())
  if inserted: queue.publish("inbox", {provider, event_id})
  return 200                                   # ack duplicates too, or the provider retries forever
```

Rules of thumb:
- Respond within the provider's timeout (often 5–30 s). Aim for less than 1 s.
- Return non-2xx **only** when you couldn't persist the event, because that's what makes
  the provider retry.
- Keep this endpoint tiny, with few dependencies and deployed on its own if you can. If
  the main app is down, a managed queue or gateway can still accept and buffer events.
- Expose the inbox table to replay tooling (OPS-3).

## 2. Signature verification (SEC-1, SEC-2)

Typical HMAC scheme (the exact header names and signed string come from the provider's docs):

```
def verify_signature(headers, raw):
    ts  = headers["X-Provider-Timestamp"]
    sig = headers["X-Provider-Signature"]          # may hold several sigs during rotation
    if ts is None or sig is None: return False
    if abs(now_epoch() - int(ts)) > 300: return False          # replay window
    signed = f"{ts}.".encode() + raw                            # exactly as the docs specify
    for secret in active_secrets(provider):                     # current + previous (rotation)
        expected = hmac_sha256(secret, signed)
        for candidate in parse_sigs(sig):
            if constant_time_equal(expected, candidate): return True
    return False
```

Pitfalls: verifying re-serialized JSON instead of the raw bytes; comparing with `==`;
skipping the check in non-production environments; logging the signature or secret on
failure; trusting `X-Forwarded-For` for IP allowlists without a trusted proxy setup.

**Fetch-back** (when the provider doesn't sign): take only the object ID from the
payload, then `GET` the object from the provider's API using your credentials, and act
on that response.

## 3. Idempotent, order-safe consumer (REL-3, REL-4, REL-9)

```
consume(msg):
  event = inbox.get(msg.provider, msg.event_id)
  if event.processed_at: return ack()                       # duplicate
  data = parse_and_validate(event.raw, schema_for(event.type))  # SEC-5
  with db.transaction():
      entity = repo.lock_for_update(data.object_id)         # or optimistic version check
      if data.provider_version <= entity.provider_version:  # stale or out of order
          inbox.mark(event, processed, note="stale")
          return ack()
      entity.apply(map_status(data.status))                 # section 9
      entity.provider_version = data.provider_version
      inbox.mark(event, processed)
  ack()
on unexpected error: retry with backoff; after N attempts → DLQ + alert (never drop)
```

If the provider sends neither a version nor a sequence: re-fetch the current object from
the provider and apply *that* (this is order-independent by construction), or use the
lifecycle's ordering rules (`settled` never goes back to `pending`).

## 4. Outbound client wrapper (REL-6, REL-7, REL-10, ARCH-3, OBS-1, OBS-2)

```
call(op, request, idempotency_key=None):
  breaker.guard(provider)                                  # fail fast while open
  rate_limiter.acquire(provider)
  for attempt in 1..MAX_ATTEMPTS:                          # e.g. 3–5
      t0 = now()
      try:
          resp = http.send(request,
                  connect_timeout=2s, read_timeout=10s,
                  headers={"Idempotency-Key": idempotency_key,   # same key on every attempt
                           "X-Request-Id": correlation_id(),
                           "Provider-Version": PINNED_API_VERSION})
          ledger.record(out, op, resp.status, latency=now()-t0,
                        provider_request_id=resp.headers.get("Request-Id"))
          if resp.ok: return map_response(resp)
          if resp.status == 429 or resp.status >= 500:
              sleep(retry_after(resp) or backoff_with_jitter(attempt)); continue
          raise ProviderRejected(map_error(resp))           # 4xx: don't retry
      except Timeout:
          ledger.record(out, op, "timeout", ...)
          if idempotency_key is None and not op.is_idempotent:
              raise OutcomeUnknown(op, request)             # REL-7: look it up, don't blind-retry
          sleep(backoff_with_jitter(attempt))
  raise ProviderUnavailable(op)

backoff_with_jitter(n) = random(0, min(cap, base * 2**n))  # "full jitter"
```

`OutcomeUnknown` should lead to a status lookup (by reference or idempotency key) or a
reconciliation entry, never to silently assuming failure and retrying a non-idempotent write.

## 5. Transactional outbox (REL-8)

Problem: `db.commit(); provider.send()`. If the process dies between the two, the
database and the provider disagree.

```
with db.transaction():
    order.status = "submitted"
    outbox.insert(id=uuid(), provider, op="create_payment", payload=..., idempotency_key=uuid())

# relay (separate worker): polls outbox or tails the DB log (CDC)
for row in outbox.pending(limit=100, for_update_skip_locked=True):
    try: client.call(row.op, row.payload, idempotency_key=row.idempotency_key)
         outbox.mark_sent(row)
    except retryable: outbox.schedule_retry(row)
    except permanent: outbox.mark_failed(row); alert()
```

The relay delivers at least once, so the idempotency key is what makes it effectively once.

## 6. Integration ledger schema (OBS-1, OBS-2, OBS-7)

One table, or one log stream, for **all** providers, instead of one ad-hoc table per
provider:

```sql
CREATE TABLE integration_ledger (
  id                  BIGSERIAL PRIMARY KEY,   -- or ULID
  occurred_at         TIMESTAMPTZ NOT NULL,
  provider            TEXT NOT NULL,           -- 'acme_pay'
  direction           TEXT NOT NULL,           -- 'inbound' | 'outbound'
  operation           TEXT NOT NULL,           -- 'payment.create' | 'webhook:payment.settled'
  status              TEXT NOT NULL,           -- 'ok' | 'http_4xx' | 'http_5xx' | 'timeout' | 'rejected_signature' | ...
  http_status         INT,
  latency_ms          INT,
  attempt             INT DEFAULT 1,
  correlation_id      TEXT NOT NULL,
  provider_request_id TEXT,
  external_id         TEXT,                    -- provider's object/event id
  internal_ref        TEXT,                    -- our entity id
  payload_ref         TEXT,                    -- pointer to redacted+encrypted payload blob
  error_code          TEXT
);
CREATE INDEX ON integration_ledger (provider, occurred_at);
CREATE INDEX ON integration_ledger (internal_ref);
CREATE INDEX ON integration_ledger (external_id);
```

Use it to drive metrics and alerts (OBS-3, OBS-4), the support lookup tools (OPS-4) and
disputes with the provider (OBS-7). Give it a retention period (PRIV-3, PRIV-6).

## 7. Reconciliation job (REL-5, OPS-2)

```
every 15m (critical) / 1h / 1d:
  window = [last_watermark - overlap, now - settle_delay]
  theirs = provider.list_objects(updated_in=window)   # paginate; respect rate limits
  ours   = repo.objects(updated_in=window, provider)
  for diff in compare(theirs, ours, key=external_id):
      case missing_ours:   enqueue_fetch_and_apply(diff.id)          # we missed a webhook
      case state_differs:  if auto_fixable(diff): apply(theirs) else open_case(diff)
      case missing_theirs: open_case(diff)                           # we think it exists, they don't
  metrics.gauge("recon.drift", count, provider); alert if drift > threshold
  advance watermark
```

When the provider has no list or search API, reconcile against their reports or
settlement files, and record that limitation in the integration doc.

## 8. Adapter / anti-corruption layer (ARCH-1)

```
# domain-facing port: your language, your types
interface PaymentsGateway:
    create_payment(cmd: CreatePayment) -> PaymentRef
    get_payment(ref: PaymentRef) -> Payment
    parse_event(raw: bytes, headers) -> DomainEvent

# one adapter per provider; the only place that imports the provider SDK
class AcmePayAdapter implements PaymentsGateway: ...
class OtherPayAdapter implements PaymentsGateway: ...

# routing / aggregation
gateway = registry.for(provider_of(account))          # multi-provider-ready
```

Domain code never sees provider enums, error classes or IDs without a wrapper. Contract
tests run the same suite against every adapter, using the fakes.

## 9. Status mapping with unknown values (ARCH-2)

```
STATUS_MAP = {"pending": PENDING, "succeeded": SUCCEEDED, "failed": FAILED, "reversed": REVERSED}

def map_status(s):
    if s in STATUS_MAP: return STATUS_MAP[s]
    metrics.inc("provider.unknown_status", provider, value=s)
    log.warn("unknown status", status=s)
    raise UnknownProviderValue(s)     # → retry later / DLQ, NOT default to success
```

An exhaustive match (Kotlin `when`, Rust `match`, TypeScript `never` checks) makes a
missing case a compile error on your own enum. The unknown-string case still has to be
handled at the parsing boundary.
