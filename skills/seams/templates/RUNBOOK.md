# <Provider name> runbook

> **When this integration fails (and it will), how do we recover?**
> Written for on-call engineers *and* support or operations colleagues. Each section says
> who can act on it.

**Owner:** <team> · **Escalation:** <channel / on-call> · **Integration doc:** [link](./<provider>.md) ·
**Provider status page:** <URL> · **Dashboards:** <links> · **Kill switch:** `<flag-name>`

## First five minutes (anyone)

1. Check the provider's status page. Is it them?
2. Open the dashboard: error rate, inbound volume, DLQ depth, latency.
3. Look up one affected entity in <support tool / ledger query> and see what we sent and received.
4. Decide: is it widespread (→ engineer on-call) or a single entity (→ section "Single entity out of sync")?

## Failure modes

Copy this block for each mode that applies (see the failure-mode catalog).

### <Name, e.g. "Events stopped arriving">

- **Who can act:** engineer / support
- **Symptoms:** <alert name, what users or support see>
- **Diagnosis:**
  1. <query / dashboard / command>
  2. <how to tell our side from theirs>
- **Resolution:**
  1. <steps, commands, tool links>
  2. <when to enable the kill switch / degraded mode>
- **Verify the fix:** <how we know it's resolved>
- **Escalate to the provider if:** <condition> → see "Contacting provider support"

### Single entity out of sync

- **Who can act:** support (with the tool) / engineer
- **Diagnosis:** compare our state with the provider's for `<entity id>` using <tool / API call>
- **Resolution:** <resync command / button>; if that's not possible, <manual procedure + approval>

### Replay events

- From the inbox: `<command>` (safe: handlers are idempotent)
- From the DLQ: `<command>`
- Re-send outbound: `<command>` (reuses idempotency keys)

## Contacting provider support  <!-- OPS-5 -->

- **Channel:** <portal / email / shared Slack> · **Hours:** <…> · **Expected response:** <…>
- **Always include:** our account ID, environment, the provider's request IDs and event IDs
  (from the ledger), UTC timestamps, expected vs. actual behaviour, and the impact.
- **Escalation:** <named contacts / severity levels>

## After the incident  <!-- OPS-7 -->

- [ ] Add or adjust the failure mode above
- [ ] Record any new undocumented behaviour in the integration doc (section 3)
- [ ] Add a regression test or fixture
- [ ] Add an alert if this was found by a customer rather than by monitoring
