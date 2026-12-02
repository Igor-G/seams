---
# Machine-readable summary: keep it in sync with the doc below.
provider: <provider-slug>            # e.g. acme_pay
name: <Provider display name>
purpose: "<one line - what this integration does for us>"
owner: <team>                        # OWN-1
oncall: <rotation / channel>
criticality: critical | important | low   # OWN-2
maturity:
  current: L0                        # L0–L4, see the checklist
  target: L3
direction: [inbound, outbound]       # which apply
api_version: <pinned version>        # LIFE-1
environments:
  sandbox: <base URL>
  production: <base URL>
secrets:                             # NAMES and locations only, never values
  - name: <SECRET_NAME>
    location: <vault path / secret manager key>
    expires: <YYYY-MM-DD or "never">
status_page: <URL>
docs: <URL to provider API docs>
data_classes: [<e.g. name, email, iban, card_token>]   # PRIV-1
dpa_signed: yes | no | n/a           # PRIV-4
last_reviewed: <YYYY-MM-DD>
---

# <Provider name> integration

> One paragraph: what the provider does, why we use it, which product features depend on it.

## 1. How the provider's system works  <!-- DOC-2 -->

The objects we care about, their lifecycle and the provider's terminology.

| Provider object | Meaning | States | Our equivalent |
|---|---|---|---|
| | | | |

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> succeeded
    pending --> failed
```

## 2. How we integrate  <!-- DOC-3 -->

**Direction:** inbound / outbound / both · **Auth:** <API key / OAuth2 client credentials / mTLS> ·
**Inbound verification:** <signature scheme / fetch-back> (SEC-1)

### Flows

```mermaid
sequenceDiagram
    participant U as Our app
    participant P as Provider
    U->>P: POST /payments (Idempotency-Key)
    P-->>U: 201 pending
    P--)U: webhook payment.succeeded
```

### Endpoints we call

| Operation | Endpoint | Idempotent? / key | Timeout | Retries | Used by |
|---|---|---|---|---|---|
| | | | | | |

### Events we receive

| Event | Meaning for us | Handler | Ordering / dedupe key |
|---|---|---|---|
| | | | |

### Fields we depend on

The fields we read; a change to any of these breaks us.

| Field | Used for | Stored? (PRIV-1) | Classification |
|---|---|---|---|
| | | | |

### Status and error mapping  <!-- ARCH-2 -->

| Provider value | Our value | Notes |
|---|---|---|
| *(unknown)* | → DLQ + alert | never default to success |

## 3. Behaviour the public docs leave out  <!-- DOC-4 -->

Observed behaviour that matters to us and is missing from, or contradicts, the provider's
docs. Newest first.

| Date | Behaviour | Evidence | Impact / workaround |
|---|---|---|---|
| | | | |

## 4. Credentials  <!-- DOC-6, SEC-4 -->

- **Where they live:** <secret manager paths per environment>
- **How to obtain:** <portal / request process / who approves>
- **Rotation:** <procedure; dual-secret overlap? last rotated / next due>
- **Scopes:** <least-privilege scopes granted and why>

## 5. Contacts & vendor  <!-- DOC-7, OWN-3..5 -->

| Role | Who / where |
|---|---|
| Internal owner | |
| Provider technical contact | |
| Provider support channel & hours | |
| Escalation path | |
| Account / commercial contact | |

- **SLA / SLO:** · **Rate limits & quotas:** · **Cost model:** · **Exit strategy / export:**

## 6. Reliability & observability  <!-- REL, OBS -->

- Ingestion: <where events land, how they're persisted, queue name>
- Idempotency: <dedupe keys / constraints>
- Retries / DLQ: <policy, DLQ name, replay command>
- Ledger: <where interactions are recorded>
- Dashboards: <links> · Alerts: <list, each linked to the runbook>
- Absence alerts (OBS-4): <expected volume / heartbeat / lifecycle SLA>
- Degraded mode & kill switch (ARCH-4/5): <flag name, behaviour while the provider is down>

## 7. Data privacy  <!-- PRIV -->

- Data stored and why: see "Fields we depend on"
- Encryption: <at rest / field-level / tokenization>
- Retention: <data / raw payloads / logs>
- Regulatory split: <who is controller/processor, DPA link, sub-processors, residency>
- Data subject requests: <how access/erasure requests are forwarded to the provider>

## 8. Testing  <!-- TEST -->

- **Local:** <fake server / fixtures / how to replay a webhook locally>
- **Dev / staging:** <sandbox account, test data, known sandbox ≠ prod differences>
- **Production verification:** <smoke check / synthetic transaction / manual check>

## 9. Lifecycle  <!-- LIFE -->

| Item | Date | Owner |
|---|---|---|
| API version <x> sunset | | |
| Certificate expiry | | |

Offboarding: <revoke creds, deregister webhooks, request deletion, archive this doc>

## 10. Provider contact log  <!-- DOC-5 -->

| Date | With | Channel | What we learned / decided |
|---|---|---|---|
| | | | |

## 11. Open questions

- [ ] TODO(ask provider): …

**Runbook:** [<provider>-runbook.md](./<provider>-runbook.md)
