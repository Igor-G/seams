<!--
  Seams: compact rules for agents that don't support skills.
  Paste this section into your AGENTS.md, CLAUDE.md, .cursor/rules, .github/copilot-instructions.md, etc.
  Full rules: https://github.com/Igor-G/seams
-->

## Third-party integrations (Seams rules)

When writing or reviewing code that calls an external service or receives events from one:

- **Look first:** reuse the project's existing HTTP client, retry, queue, outbox, ledger and secrets patterns. Propose new infrastructure instead of adding it unasked.
- **Doc first:** create or update `docs/integrations/<provider>.md` (flows, fields we depend on, auth, API version, behaviour the docs leave out). Write unknowns as `TODO(ask provider)`, never as guesses. Never put secret values in it.
- **Inbound:** verify the signature over the raw body with a constant-time comparison and a timestamp window → persist the raw event → return 2xx → process asynchronously. Make handlers idempotent with a unique (provider, event_id) constraint. Never regress state on out-of-order events (check the version, or re-fetch).
- **Outbound:** always set connect and read timeouts. Retry only timeouts, 429 and 5xx, with bounded attempts, backoff, jitter and `Retry-After`. Send an idempotency key on writes, stable across retries. A timeout means the outcome is *unknown*: look it up before you retry. Side effects tied to DB writes go through a queue or transactional outbox. Pin the API version.
- **Everywhere:** provider SDK types stay inside the adapter. Map provider statuses explicitly; unknown values go to the DLQ or an alert, never to success. Log every interaction with a correlation ID and the provider's request ID. Never log secrets or personal data. Store only the fields you need.
- **Tests:** invalid signature, duplicate event, out-of-order event, timeout, 429/5xx, unknown status. Never call production providers or trigger real side effects from tests.
- **Runbook:** for each failure mode, record how it's detected and how to recover (replay, reconcile, contact the provider).
- **Never** disable TLS verification, signature checks or validation "temporarily".
