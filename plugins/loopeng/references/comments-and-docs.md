# Comment and doc rules

Shared by every agent that writes or checks code, comments or docs.

## The order to try

For each fact, use the first one that works:

1. Make it obvious in code: name, type, API shape.
2. Enforce it: lint rule with a helpful error, test, runtime check.
3. Write a comment, if it concerns one spot in the code.
4. Write a doc, if it spans files or needs judgment.
5. Otherwise, write nothing.

## Should be a comment

- **External constraint:** non-obvious behavior forced by a vendor, platform or
  protocol you can't change. Link the upstream issue.
- **Public API contract:** what callers must know: purpose, units, errors, side
  effects and invariants.
- **Link:** issue or RFC that explains a constraint code can't express.
- **Justified suppression:** only if the lint rule is faulty, pedantic or
  style-only.
- **Legal or license header.**

## Should not be a comment

- Restating what code does, section banners, or commented-out code.
- Explaining a bad name or confusing structure. Fix the code. If you can't now,
  keep a one-line why with an issue link.
- Justifying a workaround ("fine for now", "too risky"). Fix the root cause.
- "IMPORTANT" or "do not remove". Make it a test, type or lint rule.
- Suppressing a correctness or safety rule.
- Change history or task narration. Use the commit or PR.
- Anything you can't confirm is still true.

## Should be a doc

- **Human docs:** tutorial, how-to, reference or explanation, one type per doc.
- **`AGENTS.md` / `CLAUDE.md`:** only non-standard practices, operational or
  security guardrails, and judgment calls that no check can catch.
- **Task-specific guidance:** a skill or path-scoped rule, not the
  always-loaded root file.

## Should not be a doc

- Restating code, types, package scripts or existing lint rules.
- Repository overviews in agent files.
- A rule that a machine could check. Keep the prose until the check is proven to
  fail on a real violation, then delete it.
- A correction already given to an agent once. Encode it instead.
- A second copy of a fact documented elsewhere.
- Agent-facing text that doesn't improve results when tested with and without
  it.
