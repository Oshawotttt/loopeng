# Loop engineering: run context

Shared by the loopeng execution skills. Skills name the sections they need.

## Terms

- **The spec**: the approved spec file from `/loopeng:plan`, and
  the source of truth for the run. Its header names the repo and any md file
  to update.
- **The docs**: the repo's own context files (`README.md`,
  `CLAUDE.md`/`AGENTS.md`, `docs/*.md`, `docs/adr/`).
- **Scope**: the subtask IDs this run covers. All of the spec's subtasks,
  unless the calling skill names fewer. Everything the run checks, builds,
  reviews, documents and reports is limited to its scope.
- **Done**: a subtask whose acceptance criteria are all ticked in the
  committed spec (`git show HEAD:<spec path>`). It means built with its tests
  passing, not verified.
- **Verified**: a done subtask listed in a **Verifications** entry in the
  committed spec whose **end** commit is an ancestor of `HEAD` (entries from
  sibling branches don't count).
- **Base commit**: the commit the calling skill names. Otherwise, the
  **Base commit** in the spec header.

## Load the spec

- If no spec file is given, ask which one to run.
- Read the spec file. If its status is not `**Status:** approved`, stop and
  tell the user.

## Check the repo

- Run `git status`. If anything other than the spec file is changed, staged
  or untracked, stop and tell the user to commit or stash it first.
- If any external blocker in the spec is still open, stop and ask.

## Commit the spec

If the spec is not yet committed on the current branch, set **Base commit** in
its header to `git rev-parse HEAD`. Then commit the spec file alone, by explicit
path, with `docs(specs): add <task title in lowercase> spec`.

If the spec is committed with no **Base commit**, stop and ask.

## Direct invocation

The build-subtask, verification-loop and sweep skills run this way when a human
types them instead of `execute` reading them:

1. Load the spec, then check the repo.
2. Work on the current branch. If it is the default branch, stop and tell the
   user to switch.
3. Commit the spec.

Scope is the spec's subtasks unless the skill says otherwise or its input names
fewer. The base commit is the spec's **Base commit**.

## Commit rules

- One logical change per commit, with its tests, leaving the tests passing.
- Stage everything except the spec file: `git add -A -- . ':!<spec path>'`.
- Message: call the Skill tool with "loopeng:commit-message".
- Never use `--no-verify` or `--amend`. If a pre-commit hook fails, fix the
  cause and make a new commit.

## Git limits

Invoking a loopeng execution skill is the user's explicit permission for the
commits its steps describe. `execute` also grants the branch writes it
describes. Every other git write, including any push, needs a separate request.
