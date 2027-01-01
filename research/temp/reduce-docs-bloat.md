# Reduce docs bloat

Design notes, 2027-01-01. Based on a read of the plugin files, not on outside sources. Not implemented.

This is about loopeng's gate for docs entries being too wide. Wrong agent-facing text, such as excuses for bad code, is a separate problem: see the [pstack notes](../pstack/comments-and-docs.md).

## Problem

loopeng saves facts to docs by default and never deletes any. This contradicts [`comments-and-docs.md`](../../plugins/loopeng/references/comments-and-docs.md), which puts docs fourth, after code, checks and comments. No plugin file references those rules yet.

## What goes into docs now

`plan` and the verification loop write doc deltas into the spec. In the sweep, [`docs-updater`](../../plugins/loopeng/agents/docs-updater.md) places them, plus anything in the diff that the docs don't cover.

| Item | Goes to | Verdict |
|---|---|---|
| Decision that is hard to reverse, surprising and a real trade-off | `docs/adr/` | Keep. The gate is already strict. |
| Other lasting decisions | Matching doc, as a fact | Only if code or a test can't show it. |
| Out of scope items | Matching doc | Mostly drop. Keep only surprising limits users could hit. |
| Function signatures, data shapes, DB schema, endpoints | `docs/CONTRACTS.md` or `docs/contracts/` | Likely the biggest bloat. Restates code. |
| Modules, data flow, seams | `docs/ARCHITECTURE.md` | Keep the cross-module picture. Drop per-module detail. |
| New or changed terms | Glossary | Domain terms only. |
| Any new module, interface, shape or term in the diff | Docs above | Drop as an automatic trigger. |
| "Anything else" | Matching doc | Delete this rule. It is a catch-all. |
| Codebase context and gotchas, if the spec names an md file | That file | Keep gotchas. Drop "where things live". |

## Proposed changes

1. **Flip the default in `plan`.** [`plan`](../../plugins/loopeng/skills/plan/SKILL.md) makes every lasting decision, interface and out of scope item a doc delta. Instead, write a delta only if the fact will outlast the run, and code, types, tests or one comment can't hold it.
2. **Add a gate to `docs-updater`.** It reads `comments-and-docs.md` and tries `code:`, then `test:`, then a doc, then `not recorded`. It confirms that the code or test really holds the fact. The coverage table already supports all four outcomes.
3. **Shrink contracts.** Point to the type, schema or OpenAPI file. Write only what it can't express, such as ordering, idempotency, units or external consumers. Keep full contracts only when no machine-readable source exists.
4. **Let `docs-updater` delete.** In docs the diff touches, remove stale, duplicate or code-restating text, and list each removal with its reason. Keep ADRs and unenforced guardrails.
5. **Clean existing docs separately.** Use the doc review skill planned in [`TODO.md`](../../docs/TODO.md), run by hand. It proposes deletions for approval, because the sweep only sees the current diff.

Changes 1 and 2 go together: `docs-updater` records every item not marked `transient`, so changing only `plan` leaves the second source of bloat open.

Changes 1 to 4 mainly affect `plan`, `docs-updater`, and the matching lines in the verification loop and sweep.

## Tradeoff

Some rationale disappears with the spec. Git history still has it if the spec was committed, and the `not recorded: <reason>` rows show what was dropped.
