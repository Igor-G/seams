# Seams 🧵

**Third-party integrations come apart at the seams. This is how to sew them.**

Seams is an open manifesto, checklist and set of templates for building integrations
with external systems (payment providers, banking and KYC APIs, messaging, partner
webhooks, any SDK you don't own). It also ships as a **skill for coding agents** (Claude
Code, Codex and anything that reads `AGENTS.md`), so the agent writing your webhook
handler follows the rules too.

> *"When the integration fails (and it will eventually fail), how do we recover?"*
> Seams exists to make you answer that question **before** launch.

## The eight tenets

1. **Their docs are a claim, not a contract.** Write down what actually happens.
2. **Verify everything that crosses the seam:** who sent it, what's in it, whether it arrived.
3. **Ingest first, process later.** Persist and acknowledge, then do the work.
4. **Every message arrives at least once, maybe out of order, maybe never.**
5. **If you can't see it, it's already broken.** Events that stop arriving are a signal too.
6. **Own the abstraction, rent the provider.**
7. **Store less.** Data you don't keep can't leak.
8. **It will fail.** Decide how you recover before you launch.

Read the full **[Manifesto](MANIFESTO.md)**: 66 rules in 10 areas, each with a stable
ID (`SEC-1`, `REL-3`, …) that you can cite in code review.

## What's inside

| Path | What it is |
|---|---|
| [`MANIFESTO.md`](MANIFESTO.md) | The rules and their rationale, plus maturity levels L0–L4 |
| [`skills/seams/SKILL.md`](skills/seams/SKILL.md) | Agent skill with four modes: **Build**, **Review**, **Audit**, **Document** |
| [`skills/seams/references/checklist.md`](skills/seams/references/checklist.md) | Every rule plus *how to verify it in code* |
| [`skills/seams/references/patterns.md`](skills/seams/references/patterns.md) | Reference designs: webhook ingestion, signature verification, idempotent consumer, outbound client, outbox, ledger schema, reconciliation, adapter |
| [`skills/seams/references/failure-modes.md`](skills/seams/references/failure-modes.md) | Catalog of the ways integrations fail, with detection, prevention, recovery and tests |
| [`skills/seams/templates/INTEGRATION.md`](skills/seams/templates/INTEGRATION.md) | Per-integration doc template (machine-readable YAML frontmatter + human sections) |
| [`skills/seams/templates/RUNBOOK.md`](skills/seams/templates/RUNBOOK.md) | Troubleshooting playbook for engineers *and* support staff |
| [`skills/seams/examples/acme-pay.md`](skills/seams/examples/acme-pay.md) | A completed integration doc for a fictional provider |
| [`snippets/AGENTS.md`](snippets/AGENTS.md) | A compact rules block to paste into `AGENTS.md`, `CLAUDE.md`, Cursor or Copilot instructions |

## Maturity levels

| Level | Name | In one line |
|---|---|---|
| L0 | Connected | Works on the happy path |
| L1 | Safe & documented | You know what it does; nobody can forge or leak through it |
| L2 | Observable | You find out it's broken before your customers do |
| L3 | Recoverable | When it breaks, you can repair it without heroics |
| L4 | Resilient | It degrades gracefully and survives the provider's bad days |

Minimum before production: **critical → L3**, **important → L2**, **low → L1**.

## Use it with a coding agent

### Claude Code

As a plugin:

```text
/plugin marketplace add Igor-G/seams
/plugin install seams@seams
```

Or copy the skill alone:

```bash
git clone https://github.com/Igor-G/seams
cp -r seams/skills/seams ~/.claude/skills/        # all projects
# or: cp -r seams/skills/seams .claude/skills/    # this project only (commit it to share with your team)
```

To offer it to everyone who works in a repository, add this to the project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "seams": { "source": { "source": "github", "repo": "Igor-G/seams" } }
  },
  "enabledPlugins": { "seams@seams": true }
}
```

You don't need to mention the skill: Claude loads it on its own when a task involves an
integration. To call it explicitly, use `/seams:seams` (plugin) or `/seams` (copied
skill), e.g. `/seams:seams audit our KYC integration`.

The skill loads only when it triggers. To apply the core rules even to small edits that
wouldn't trigger it, also paste [`snippets/AGENTS.md`](snippets/AGENTS.md) into your
`CLAUDE.md`.

### Codex

```bash
cp -r seams/skills/seams ~/.codex/skills/          # user-wide
# or: cp -r seams/skills/seams .agents/skills/     # this repository
```

### Any other agent

Paste [`snippets/AGENTS.md`](snippets/AGENTS.md) into your `AGENTS.md`, `CLAUDE.md`,
`.cursor/rules` or `.github/copilot-instructions.md`.

### Things to ask your agent

```text
Add a webhook handler for Acme Pay payout events.             → Build mode
Review this PR against the seams rules.                       → Review mode
Audit our Stripe integration. What maturity level are we at?  → Audit mode
Write the integration doc and runbook for our KYC provider.   → Document mode
```

The skill checks your codebase's existing patterns before it writes new ones. It cites
rule IDs in reviews, writes unknowns as `TODO(ask provider)` instead of guessing, and never
calls production providers from tests.

## Use it without an agent

1. Copy `templates/INTEGRATION.md` to `docs/integrations/<provider>.md` and fill it in.
2. Copy `templates/RUNBOOK.md` next to it.
3. Set `criticality` and a target `maturity` in the frontmatter.
4. Use [`checklist.md`](skills/seams/references/checklist.md) in design reviews and PR templates.

## Contributing

New rules, sharper wording, more patterns, language-specific examples and stories of
integrations that tore are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
