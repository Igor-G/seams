# Contributing to Seams

Thanks for helping make integrations less fragile.

## Proposing a rule

A good rule:

1. **Prevents a real failure.** Describe the incident or failure mode it addresses. Anonymize company and provider names.
2. **Can be checked.** Add a "how to verify" hint for `skills/seams/references/checklist.md`.
3. **Has a clear level.** MUST (don't ship without it) or SHOULD (needs a written reason to skip).
4. **Has a home.** It fits one of the areas (DOC, OWN, SEC, PRIV, REL, OBS, ARCH, TEST, LIFE, OPS) and has the next free ID. IDs are never reused or renumbered; retired rules are marked *withdrawn*.

A rule change touches up to four places. Keep them in sync:

- `MANIFESTO.md`: the rule and its rationale
- `skills/seams/references/checklist.md`: the rule and its verification hint
- `skills/seams/references/failure-modes.md`: if the rule handles a failure mode
- the maturity tables in `MANIFESTO.md`, `checklist.md` and `README.md`: if the rule raises a level's bar

## Changing the skill

- Keep `SKILL.md` short. Detail goes into `references/`, which the agent loads on demand.
- Test the change with at least one agent (Claude Code or Codex) on a real or sample repo
  in each mode you touched, and describe the results in the PR.

## Style

- Plain language, short sentences, one idea per rule.
- Be vendor-neutral. Real providers may appear as examples of a mechanism, never as recommendations.
- Never put real secrets, customer data or internal URLs in examples.
