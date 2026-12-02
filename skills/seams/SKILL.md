---
name: seams
description: Rules and workflow for building, reviewing, auditing and documenting third-party integrations (external APIs, webhooks, provider SDKs, payment, banking, KYC, messaging or partner systems). Use when writing or changing code that calls an external service or receives events from one (webhook handlers, API clients, provider adapters, sync jobs), when reviewing such a change, or when asked to audit an integration or write its documentation or runbook.
---

# Seams: third-party integration guardrails

Every integration is a seam where your system is stitched to someone else's, and seams
are where things tear. Work from these tenets:

1. Their docs are a claim, not a contract. Write down what actually happens.
2. Verify everything that crosses the seam: who sent it, what's in it, whether it arrived.
3. Ingest first, process later.
4. Every message arrives at least once, maybe out of order, maybe never.
5. If you can't see it, it's already broken. Events that stop arriving are a signal too.
6. Own the abstraction, rent the provider.
7. Store less.
8. It will fail. Decide how you recover before you launch.

Rule IDs (`SEC-1`, `REL-3`, …) refer to `references/checklist.md`. Cite them in reviews
and summaries.

## Choose the mode

| The user wants to… | Mode |
|---|---|
| add or change integration code | **Build** |
| review a diff or PR that touches integration code | **Review** |
| assess an existing integration end to end ("how solid is our X integration?") | **Audit** |
| write or refresh an integration's documentation or runbook | **Document** |

## Step 0: Discover (every mode)

Look before you write. Integration infrastructure usually exists already, and a second
pattern next to it is worse than either one alone.

- Search for existing building blocks: HTTP client wrappers; retry, backoff and circuit
  breaker utilities; webhook routes; signature helpers; adapter or provider directories;
  queues and consumers; an outbox table; external call logs or ledger tables (often named
  `*_external_logs`, `*_webhook_events`, `*_requests`); the secrets and config mechanism;
  feature flags.
- Find the integration doc (`docs/integrations/<provider>.md` or similar) and its runbook.
- Work out the **criticality** (money movement, compliance or core user flows → `critical`).
  Ask the user only if it's unclear and would change what you do.
- If provider docs are available, read the relevant pages. Treat them as claims, and
  record contradictions you find in the code or tests.

Then follow the project's existing patterns. If a rule needs infrastructure the project
lacks (a queue, a separate ingestion service, a ledger), **propose** it to the user with a
smaller interim step. Don't add new infrastructure on your own.

## Build mode

1. **Doc first.** Create or update the integration doc from `templates/INTEGRATION.md`
   with the flows, the fields you depend on, auth, the environments and the API version.
   Write anything you can't verify as `TODO(ask provider): …`, never as a guess.
2. **Implement** to the non-negotiables below. For reference designs see
   `references/patterns.md`.
3. **Test the failure modes** that apply, listed in `references/failure-modes.md`. At
   minimum: invalid signature, duplicate event, out-of-order event, timeout, 429/5xx and an
   unknown status value.
4. **Update the runbook** (`templates/RUNBOOK.md`) for every new failure mode you
   introduce or handle.
5. **Report**: what you built, rules deliberately left unmet (with ID and reason), open
   questions for the provider, and the maturity level reached against the target.

### Non-negotiables

Inbound (webhooks, callbacks, pushed files):
- Verify the signature over the **raw bytes** with a constant-time comparison, and enforce
  a timestamp window (SEC-1, SEC-2). If the provider doesn't sign, use fetch-back and say so.
- Persist the raw event, then return 2xx quickly, then process asynchronously (REL-1).
  Return non-2xx only when the event couldn't be persisted, so that the provider retries.
- Make processing idempotent with a **unique constraint** on (provider, event ID) (REL-3).
- Never regress state on an older event: compare versions or timestamps, or re-fetch (REL-4).
- Validate the payload against a schema and handle unknown types and statuses
  deliberately (SEC-5, ARCH-2).

Outbound (API calls, SDK calls, file drops):
- Give every call an explicit connect and read timeout (REL-6).
- Retry only retryable errors (timeouts, 429, 5xx), with bounded attempts, exponential
  backoff and jitter, and honor `Retry-After` (REL-6, ARCH-3).
- Send an idempotency key on every non-idempotent write the provider supports, and keep
  that key stable across retries (REL-6).
- Treat a timeout as **unknown**: look up the outcome before you retry or compensate (REL-7).
- Fire-and-forget side effects go through a queue or outbox, never as a dual write inside
  a request (REL-8).
- Pin the API version explicitly (LIFE-1).

Everywhere:
- Provider types and SDK objects stay inside the adapter. The rest of the code sees your
  domain types (ARCH-1).
- Record every interaction in the ledger, or the project's existing equivalent, with a
  correlation ID and the provider's request ID (OBS-1, OBS-2).
- Secrets come from the project's secret mechanism. Never put a secret in code, fixtures,
  logs, docs, commit messages or prompts. Add placeholders to `.env.example` or the
  equivalent (SEC-4, DOC-6).
- Redact secrets and personal data from logs and stored payloads. Store only the fields
  you need (SEC-6, PRIV-1, PRIV-6).

### Never

- Never call a **production** provider endpoint, or trigger real side effects (payments,
  messages, filings), from tests or while exploring. Use a sandbox only when the user
  confirms it's available and safe to use.
- Never disable TLS verification, signature checks or schema validation to make something
  work, even temporarily.
- Never invent provider behaviour. If the docs are silent, write an open question.
- Never swallow an error or map an unknown provider status to success.

## Review mode

Read the diff, then walk the sections of `references/checklist.md` that it touches.
Report each finding as:

```
[BLOCKER|SHOULD|NIT] RULE-ID: file:line: what is wrong → concrete fix
```

These are always **BLOCKER**: no origin verification on inbound events; secrets in code,
logs or fixtures; an outbound call without a timeout; a non-idempotent handler for events
delivered at least once; business logic in the webhook request path with no durable
persistence first; sensitive personal data logged; TLS verification disabled.

Also flag what's missing: integration code changed but the doc or runbook didn't, a new
failure mode without a test, or a new provider status without a mapping.

## Audit mode

1. Discover (step 0), then read the adapter, the inbound handlers, the outbound client,
   the jobs, the tests, the doc and the runbook.
2. Score every section of `references/checklist.md`: ✅ met / ⚠️ partial / ❌ missing /
   ❓ unknown (needs a human or the provider). Cite evidence (file:line) for each ✅ and ⚠️.
3. Work out the maturity level (L0–L4, defined in `references/checklist.md`) and compare
   it with the target for this criticality.
4. Write the report in this shape:

```markdown
# Integration audit: <provider>
Criticality: <…> · Current level: L<n> · Target: L<m>

## Top risks (ordered by risk reduced per unit of effort)
1. RULE-ID: risk in one sentence → fix · effort S/M/L

## Scorecard
| Section | Status | Evidence / gap |

## Undocumented behaviour found in code
## Open questions (for the team / for the provider)
```

Offer to save the report next to the integration doc. Don't change code in audit mode
unless the user asks.

## Document mode

Fill `templates/INTEGRATION.md` and `templates/RUNBOOK.md` from the code: endpoints,
events, fields read, status mappings, config keys, the secret *names* (never their values),
retries and timeouts, the jobs. Derive the failure modes from the actual error handling.
Leave what code can't tell you (contacts, SLA, DPA status, the contact log) as clearly
marked `TODO(owner)` items, and list them for the user at the end. `examples/acme-pay.md`
shows a filled-in doc.

## Files

- `references/checklist.md`: every rule with its ID and how to verify it in code; the maturity levels.
- `references/patterns.md`: reference designs (webhook ingestion, signatures, idempotent
  consumer, outbound client, outbox, reconciliation, ledger schema, adapter).
- `references/failure-modes.md`: the failure-mode catalog with detection, prevention,
  recovery and tests.
- `templates/INTEGRATION.md`, `templates/RUNBOOK.md`: document templates.
- `examples/acme-pay.md`: a completed integration doc.
