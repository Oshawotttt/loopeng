# Keeping comments and docs useful

This is about reducing wrong agent-facing text: comments, docs, rules and skills that go stale or excuse bad code, and that later agents then follow. It is based on the views of pstack's Lauren Tan, mainly her lecture "All Code Is Slop (Except Mine)". Part 1 is her claims by source, and part 2 is my synthesis and how loopeng will apply it.

Limits: the talk and podcast were read as transcripts, the one cited paper as an abstract, and X posts as previews and search excerpts.

# Part 1: Lauren Tan

## Video: "All Code Is Slop (Except Mine)"

AI Engineer, Nov 2026. [Video](https://www.youtube.com/watch?v=O_zcc6Xl12g), [transcript](https://ainotes.us/summary/all-code-is-slop-except-mine-lauren-tan-spacexsi). Timestamps are approximate.

- **Order of preference** (1:58 to 2:48): API design, architecture, lint rules, types and tests. Then runtime and formal verification. Prose (rules, skills, `AGENTS.md`) last, for things that need judgment.
- **Corrections:** make each one a deterministic check "instead of adding another line to your rules or your agents.md" (2:59).
- **Comments:** her team decided to "ban 99% of comments" (8:12). She doesn't say which 1% survives.
  - They go stale, and people don't read them (8:12).
  - They give agents an "escape hatch to justify not doing the right thing because it's hard" (8:12). Agents justified timer-based quick fixes in comments, and the timers spread (7:44).
  - Worst, "they're not enforceable". Lint rules replace them, with errors that tell the agent to fix the root cause (8:41).
- **Docs:** agents also use docs, rules and skills as excuses, and later agents treat that text as a hard rule (7:02). She doesn't ban them: her team keeps runtime verification skills (10:18).

## pstack

Her published skills, in [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack).

**[`comment-sicko`](https://github.com/cursor/plugins/blob/main/pstack/agents/comment-sicko.md)** decides which comments to keep. It keeps only:

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor or protocol.
- `// prettier-ignore`, and suppressions of lint rules that are faulty, pedantic or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint code can't express.

It deletes everything else, including anything it is unsure about. It flags surprises in your own code for a rename, extraction, type or redesign.

**[`no-comments`](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md)** runs `comment-sicko`, then fixes the root cause in the flagged code. For "do not remove" comments, it offers a type, runtime check, test or CI lint. `poteto-mode` runs it after the code is written and before review. It gives the coding agent no comment ban up front.

**[`no-prose`](https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md)** prunes agent-facing docs: `AGENTS.md`, `CLAUDE.md`, rules, skills, and architecture or spec docs. It is run by hand.

- Delete claims that restate code, types, package scripts or existing checks.
- Turn enforceable claims into types, lints or tests. Prove that each check fails on a real violation, then delete the text.
- Keep operational, risk and policy guardrails until enforcing code exists.
- Keep root files to what checks can't catch. Put task-specific judgment in on-demand skills or path-scoped rules.
- Run tasks with and without the remaining text. Delete what doesn't help.

**[`principle-encode-lessons-in-structure`](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-encode-lessons-in-structure/SKILL.md)**: when you write an instruction a second time, make it a lint, metadata flag, runtime check or script. If it needs judgment, make it more prominent and add an example of the failure.

**[`technical-writing`](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)**: each doc is one type only: tutorial, how-to, reference or explanation. Design decisions, history, constraints and alternatives belong in explanation.

**Pull requests**

- [#162](https://github.com/cursor/plugins/pull/162): "If a workaround needs a paragraph-long comment to justify it, the code is wrong."
- [#779](https://github.com/cursor/plugins/pull/779): moves facts from 14 comments into names, such as `quote` to `escapeMermaidQuotes`.

## Podcast: Syntax #1064

Dec 2026. [Transcript](https://syntax.fm/show/1064/stop-writing-markdown-for-your-ai/transcript).

- "You're only allowed to have a comment if it links a URL" (9:49), taken to mean an upstream problem outside the team's control.
- Comments and markdown are "particularly insidious because they affect future agent conversations without you realizing it."
- A check can find comments by their syntax (7:02). It can't easily judge docs, rules and skills (7:20), so her team runs evals on rules and skills (7:36). She calls this "kind of unsolved" (7:43).
- Some rules and skills were "written for a model three generations ago" and confuse newer models (9:32).

## X posts

- [Oct 13, 2026](https://x.com/poteto/status/2110149626133438732): "ban and delete most if not all code comments!" Agents copy what exists, so a comment explaining a workaround spreads.
- [Oct 14, 2026](https://x.com/poteto/status/2110214162400137637): comments also waste tokens.
- [Dec 3, 2026](https://x.com/poteto/status/2128593148456898836): most unstructured text in a codebase "is a liability." It can hurt model performance, so run evals.

# Part 2: Synthesis

## Summary

"Ban comments" is an overstatement. It's a statement used by Lauren (likely created by AI 😊) likely to garner more attention.

In summary, AI often uses agent-facing text to write justifications, which the next agent can use as an excuse to continue sloppy work. The text also gives a false sense of security, because it's unenforceable. So plain-text decisions about checks or "don'ts" should become deterministic checks where possible.

In the spirit of reducing comments and doc entries, I realised that loopeng produces a lot of doc bloat. Lauren tackles this as well, although she doesn't talk about it as much. I build on her rules with what I've learnt from the kinds of doc entries loopeng produces.

## Integration into loopeng

Every agent uses the comment and doc rules in the repo's `CLAUDE.md`. If it has none, they fall back to [`references/comments-and-docs.md`](../../plugins/loopeng/references/comments-and-docs.md). The rules are applied twice:

1. **While implementing.** `CLAUDE.md`, set up by init, tells the implementer the rules. pstack only fixes comments after the code is written. But a comment that excuses a temporary fix needs a code change. Giving it the rules up front, prevents implementation work from moving into the final sweep. As I prefer it to stay as checks.
2. **In the final sweep.** A dedicated agent checks comments against the rules, like pstack's `comment-sicko`. This is because `CLAUDE.md` is only an instruction: it isn't enforced, and it is easier to ignore as the context window fills.

## Rules' origin

They follow pstack's keep list, not the stricter podcast rule.

These rules are not from Lauren:

- **[arXiv 2602.11988](https://arxiv.org/abs/2602.11988):** keep non-standard practices in agent files, and leave repository overviews out.
- **My own judgment:** what an API contract comment covers, the one-line why for code you can't fix now, no change history in comments, no second copy of a documented fact, and the order of comment, doc, then nothing.

## Doc bloat

My susicion is that in loopeng, every subtask in the spec also has a **Doc deltas** field, which likely nudges the AI to fill it in each time, even though "none" is allowed. Also, I explicitly wrote that the spec may be deleted after a run, and that everything lasting in it must become a doc delta first. So loopeng records by default, even when code or tests already hold the fact.

So, I changed the default to not recording the changes. A fact gets a doc entry only if it will outlast the task, and code, types, tests or a comment can't hold it. For example, a function signature stays in code, but "retries must reuse the same idempotency key" gets an entry if nothing enforces it.

The trade-off is reasoning behind some decision goes when the spec is deleted. I accept that because git history keeps committed specs, and hard-to-reverse decisions still get an ADR.
