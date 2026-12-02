# The Seams Manifesto

> Every third-party integration is a seam: the place where your system is stitched to
> someone else's. Seams are where things tear.

You don't own the other side. Its documentation is incomplete, its behaviour changes
without notice, its outages become your outages, and its support team will ask you for
evidence you may not have kept. This manifesto is a set of rules for building
integrations that you can understand, observe, and recover, before you need to.

Rules have stable IDs (`SEC-1`, `REL-3`, …) so that people and coding agents can cite
them in reviews. **MUST** means "don't ship without it". **SHOULD** means "have a written
reason if you skip it".

---

## The eight tenets

1. **Their docs are a claim, not a contract.** Write down what actually happens.
2. **Verify everything that crosses the seam:** who sent it, what's in it, whether it arrived.
3. **Ingest first, process later.** Persist and acknowledge, then do the work.
4. **Every message arrives at least once, maybe out of order, maybe never.**
5. **If you can't see it, it's already broken.** Events that stop arriving are a signal too.
6. **Own the abstraction, rent the provider.**
7. **Store less.** Data you don't keep can't leak.
8. **It will fail.** Decide how you recover before you launch.

---

## 1. Documentation — `DOC`

| ID | Rule |
|----|------|
| DOC-1 | **MUST** keep an integration doc in the repository, next to the code (e.g. `docs/integrations/<provider>.md`), based on the [template](skills/seams/templates/INTEGRATION.md). *Why: wikis go stale. Docs in the repo get reviewed in PRs, and coding agents can read them.* |
| DOC-2 | **MUST** describe **how the provider's system works**: its domain model, and the objects you care about with their states and lifecycle, not just the endpoints you call. |
| DOC-3 | **MUST** describe **how you integrate**: direction(s), flows (a sequence diagram is ideal), endpoints and events used, the fields you depend on, the auth method, and the environments. |
| DOC-4 | **MUST** record **behaviour the public docs leave out**: anything observed that is missing from or contradicts the docs, limited to what matters to you. Give each entry a date and evidence (a ledger ID, ticket or log link). |
| DOC-5 | **SHOULD** keep a **provider contact log**: a dated entry for every meeting, email or ticket with the provider that produced relevant information or a decision. *Why: what people only remember leaves when they leave.* |
| DOC-6 | **MUST** document **where credentials live and how to obtain and rotate them**, and never the secrets themselves. Include the expiry dates of keys and certificates. |
| DOC-7 | **MUST** list **contacts**: the internal owner, the provider's technical contact, the support channel, the escalation path, and the provider's status page. |

## 2. Ownership & vendor — `OWN`

| ID | Rule |
|----|------|
| OWN-1 | **MUST** have an owning team, and the integration **MUST** be covered by someone's on-call. |
| OWN-2 | **MUST** classify **criticality** (`critical` / `important` / `low`). Criticality sets the minimum [maturity level](#maturity-levels). |
| OWN-3 | **SHOULD** write down the provider's SLA, support hours and response times, rate limits and quotas. |
| OWN-4 | **SHOULD** know the cost model (per call, per event, per user) and monitor spend when pricing is usage-based. |
| OWN-5 | **SHOULD** have an exit strategy: what replacing this provider would take, and what data you can export. |

## 3. Security — `SEC`

| ID | Rule |
|----|------|
| SEC-1 | **MUST** verify the **origin of every inbound event**: check the signature (HMAC or asymmetric) over the *raw* request body with a constant-time comparison, and reject the event if the signature is missing or invalid. If the provider offers no signatures, use mTLS, an IP allowlist plus a secret URL token, or **fetch-back** (ignore the payload's data and re-read the object from the provider's API). |
| SEC-2 | **MUST** protect against **replay**: enforce a timestamp tolerance window (e.g. 5 minutes) and deduplicate on event ID. |
| SEC-3 | **MUST** send every outbound request over TLS with certificate verification on, with no "temporary" `verify=False`. **SHOULD** sign requests where the provider supports it. |
| SEC-4 | **MUST** keep secrets in a secret manager, with separate credentials per environment and least-privilege scopes. **SHOULD** have a tested rotation procedure that accepts two valid secrets during the overlap. |
| SEC-5 | **MUST** treat provider payloads as **untrusted input**: validate them against a schema, enforce size limits, never deserialize into executable types, and guard against SSRF when you follow URLs the provider supplies. |
| SEC-6 | **MUST NOT** log secrets, tokens, auth headers, full card or account numbers, or other sensitive identifiers. Redact by default and allowlist what may be logged. |
| SEC-7 | **SHOULD** pin provider SDK versions and review their upgrades like any other dependency, because they are part of your supply chain. |

## 4. Data privacy — `PRIV`

| ID | Rule |
|----|------|
| PRIV-1 | **MUST** store **only the data you need**. Keep a data map: every stored field, why it's stored, and its classification. |
| PRIV-2 | **MUST** encrypt sensitive data at rest and in transit. **SHOULD** prefer the provider's tokens over raw values (tokenization) and use field-level encryption for highly sensitive data. |
| PRIV-3 | **MUST** set retention periods for stored provider data, raw payloads and logs, and **SHOULD** enforce them automatically. |
| PRIV-4 | **MUST** define the regulatory split (GDPR, CCPA and similar): what you are responsible for, what the provider is responsible for (a signed DPA, sub-processors, data residency), and how the two of you interact on these matters. |
| PRIV-5 | **MUST** forward data subject requests (access, erasure) to every provider that holds that subject's data. The procedure is documented, ideally automated, and leaves evidence. |
| PRIV-6 | **MUST** treat raw payload archives, the ledger and logs as personal data stores too: redact, encrypt and expire them. |

## 5. Reliability & delivery semantics — `REL`

| ID | Rule |
|----|------|
| REL-1 | **MUST** **ingest first, process later**. Inbound endpoints authenticate, durably persist the raw event, acknowledge quickly (2xx) and hand off to asynchronous processing. No business logic runs in the request path. |
| REL-2 | **SHOULD** make the ingestion layer **highly available and boring**: as small as possible and deployed independently of the main application (a separate service, a managed gateway or a queue), so that application deploys or outages don't lose events. |
| REL-3 | **MUST** assume **at-least-once** delivery: every handler is idempotent and deduplicates on the provider's event ID or a natural key, enforced by a unique constraint rather than an in-memory check. |
| REL-4 | **MUST** assume **out-of-order** delivery: compare provider versions, sequence numbers or timestamps and never regress state, or re-fetch the current state from the provider. |
| REL-5 | **MUST** assume events can **go missing**: back up critical flows with reconciliation (OPS-2) or polling. |
| REL-6 | **MUST** give every outbound call a **timeout** (connect and read). Retries **MUST** be bounded, use exponential backoff with jitter, and apply only to retryable errors. Non-idempotent operations **MUST** send idempotency keys when the provider supports them. |
| REL-7 | **MUST** treat a **timeout as "unknown", not as "failed"**. Have a way to look up the outcome of an operation (by idempotency key or reference) before you retry or compensate. |
| REL-8 | **MUST** send events that don't need a meaningful response through a **message queue**. Outbound side effects tied to a database change **SHOULD** use the **transactional outbox** pattern instead of dual writes. |
| REL-9 | **MUST** route messages that fail processing to a **dead-letter queue** that is monitored and replayable. Nothing is dropped silently. |
| REL-10 | **SHOULD** isolate providers with circuit breakers and bulkheads (separate pools and limits), so that one slow provider can't exhaust shared threads or connections. |

## 6. Observability — `OBS`

| ID | Rule |
|----|------|
| OBS-1 | **MUST** record every inbound and outbound interaction in an **integration ledger**: one generic store for all providers, not an ad-hoc table per provider. It records direction, provider, operation or event type, external and internal IDs, correlation ID, status, latency and a reference to the redacted payload. |
| OBS-2 | **MUST** propagate **correlation IDs** from inbound requests through processing to outbound calls, and log the **provider's request IDs**, because provider support will ask for them. |
| OBS-3 | **MUST** keep metrics per integration: call rate, error rate by class, latency (p50/p95/p99), inbound event volume, processing lag, retries, rate-limit hits and dead-letter queue depth. |
| OBS-4 | **MUST** **alert when expected events stop arriving**: volume below baseline, a missed heartbeat or a stalled lifecycle (e.g. "authorized but never settled after 24 h"). *Why: "the provider says they always send it" can only be checked this way.* |
| OBS-5 | **MUST** make alerts actionable and link each one to its runbook entry. |
| OBS-6 | **SHOULD** route the provider's status page, changelog and deprecation notices to the owning team. |
| OBS-7 | **SHOULD** keep enough history in the ledger to **settle disputes with evidence** ("we received no event for X between 10:02 and 10:47 UTC"). |

## 7. Architecture & scalability — `ARCH`

| ID | Rule |
|----|------|
| ARCH-1 | **MUST** put provider-specific code behind an **anti-corruption layer**: an internal interface in your own domain language. Provider types and SDK objects don't leak past the adapter. Your system is the aggregator, ready for more than one provider. |
| ARCH-2 | **MUST** map provider statuses and error codes to your domain **explicitly**. Unknown values are handled deliberately: never a crash, never a silent mapping to "success". |
| ARCH-3 | **MUST** respect rate limits proactively with client-side throttling and by honoring `Retry-After`. **SHOULD** apply backpressure through queues and use batch or bulk endpoints where they exist. |
| ARCH-4 | **SHOULD** have a **kill switch** (a feature flag) per integration, plus provider failover where it applies. |
| ARCH-5 | **SHOULD** define a **degraded mode**: what the product does while the provider is down (queue and retry later, use a fallback provider, or disable the feature with a clear message). |
| ARCH-6 | **MUST** configure base URLs, timeouts, limits and API versions per environment instead of hard-coding them. |

## 8. Testability — `TEST`

| ID | Rule |
|----|------|
| TEST-1 | **MUST** make the integration **testable locally without the real provider**, using a fake server or fixtures recorded from the sandbox. Inbound events can be replayed locally. |
| TEST-2 | **MUST** connect a **dev/staging** environment to the provider's sandbox and document how the sandbox differs from production. |
| TEST-3 | **MUST** know how to **verify in production** safely: a post-deploy smoke check, synthetic or canary transactions, or a documented manual check. |
| TEST-4 | **MUST** test the **unhappy paths**: timeouts, 429s, 5xx errors, malformed payloads, invalid signatures, duplicates, out-of-order and missing events. See the [failure-mode catalog](skills/seams/references/failure-modes.md). |
| TEST-5 | **SHOULD** run contract tests against fixtures to detect schema drift, and refresh the fixtures periodically. |
| TEST-6 | **MUST** test idempotency: processing the same event twice gives the same state as processing it once. |

## 9. Change & lifecycle — `LIFE`

| ID | Rule |
|----|------|
| LIFE-1 | **MUST** pin the provider's API version explicitly (header or URL), never "latest", and record it in the integration doc. |
| LIFE-2 | **SHOULD** keep a deprecation calendar in the doc: known sunset dates, each with an owner. |
| LIFE-3 | **SHOULD** release integration changes behind flags, gradually, with a tested rollback. |
| LIFE-4 | **SHOULD** migrate between versions or providers with shadow or dual runs and compare the results before switching. |
| LIFE-5 | **MUST** offboard deliberately: revoke credentials, deregister webhooks, request data deletion from the provider, and archive the doc. |

## 10. Troubleshooting & recovery — `OPS`

| ID | Rule |
|----|------|
| OPS-1 | **MUST** have a **runbook** before launch that answers *"When this integration fails (and it will), how do we recover?"* It lists the known failure modes, each with symptoms, diagnosis and resolution. See the [runbook template](skills/seams/templates/RUNBOOK.md). |
| OPS-2 | **MUST** have a **reconciliation** procedure for out-of-sync state, compared against the provider as the source of truth. For critical integrations it **SHOULD** be a scheduled job that detects drift and repairs it or flags it. |
| OPS-3 | **MUST** have **replay** tooling that re-processes stored raw events and re-sends outbound messages. Idempotency (REL-3) makes replay safe. |
| OPS-4 | **SHOULD** give support **internal tools** (an admin UI or CLI) to look up an entity's integration history, trigger a resync or replay, all audited and without direct database access. |
| OPS-5 | **MUST** document **how to contact provider support**: the channel, the information to include (request IDs, timestamps, account IDs), expected response times and escalation. |
| OPS-6 | **SHOULD** onboard **engineers and non-engineers** (support, operations) on what the integration does, how to triage it and when to escalate. |
| OPS-7 | **MUST** update the runbook and the doc's list of undocumented behaviour after every incident. |

---

## Maturity levels

Not every integration needs everything on day one. Pick a target from the integration's
criticality (OWN-2) and track progress in the frontmatter of its integration doc.

| Level | Name | Means | Key rules |
|---|---|---|---|
| **L0** | Connected | Works on the happy path. | – |
| **L1** | Safe & documented | You know what it does and nobody can forge or leak through it. | DOC-1…7, OWN-1, OWN-2, SEC-1…6, PRIV-1…2, REL-6 (timeouts) |
| **L2** | Observable | You find out it's broken before your customers do. | OBS-1…5, ARCH-2, TEST-1, TEST-2 |
| **L3** | Recoverable | When it breaks, you can repair it without heroics. | REL-1, REL-3…5, REL-7…9, OPS-1…3, OPS-5, TEST-3, TEST-4, TEST-6 |
| **L4** | Resilient | It degrades gracefully and survives the provider's bad days. | REL-2, REL-10, ARCH-1, ARCH-3…5, OPS-4, LIFE-1…3, TEST-5 |

**Minimum before production:** `critical` → L3 (L4 within a quarter) · `important` → L2 ·
`low` → L1.
