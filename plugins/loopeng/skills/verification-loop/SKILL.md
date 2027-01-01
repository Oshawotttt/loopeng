---
name: verification-loop
description: Verify one or more built subtasks of an approved spec on the current branch, fix them until verification passes, then record the PASS in the spec.
argument-hint: <path to an approved spec file> [subtask IDs]
disable-model-invocation: true
---

# Loop engineering: verification loop

Input when typed by a human: $ARGUMENTS

This skill verifies its scope, one or more done subtasks, as one unit. It
builds no subtasks. Its caller decides when verification runs and what each
scope holds.

Read `../../references/run.md`, relative to this skill's base directory, for
the terms and **Commit rules**. When `execute` reads this file, it supplies
the spec path, the scope and the base commit. Otherwise, follow **Direct
invocation** there. If the input names no subtasks, the scope is every done
subtask that is not verified.

Agents used:
- `objectiveness-verifier`: a fresh one checks every verification prompt is
  objective before it is sent on.
- `main-verifier`: one per run, shared by every verification in it. It reads
  the spec itself.

## 1. Check the scope

If a subtask in scope is not done, stop and list it. If the scope is empty,
say so and stop.

Find the **change start**. Each subtask's work sits between two commits that
touch the spec file, the second of which ticks its criteria:

1. List the commits that touch the spec, oldest first:
   `git log --reverse --format="%H %s" <base commit>..HEAD -- <spec path>`.
2. Find the first one that completes a subtask in scope (it ticks the
   subtask's acceptance criteria).
3. The change start is the commit just before it in the list, or the base
   commit if there is none.

## 2. Verify: objectiveness check, then the main verifier

Every verification prompt goes through two agents, in order:

1. **`objectiveness-verifier`** (`subagent_type: "loopeng:objectiveness-verifier"`,
   a fresh one each time, `run_in_background: false`). Send it the exact prompt
   you intend to give the main verifier. It only judges whether the prompt is
   objective and returns **PASS** or **FAIL**.
   - **FAIL**: rewrite the prompt without the quoted lines and send it to a new
     objectiveness verifier. Nothing goes to the main verifier.
   - **PASS**: send that exact prompt, unchanged, to the main verifier.
2. **`main-verifier`** (`subagent_type: "loopeng:main-verifier"`).
   - If the caller supplied a main verifier agent ID, continue that agent with
     `SendMessage` for every round, including the first.
   - Otherwise spawn a new one for the first round and keep its agent ID. Use
     `SendMessage` to that agent for every later round.
   - Re-verification after a FAIL goes to the same agent, so it re-checks its
     own findings.
   - Pass no summary of earlier subtasks.

Every verification prompt uses this template, with one subtask line per
subtask in scope. Fill in the blanks and add nothing else:

```
Verify the subtasks below. Spec: `<spec path>`.

- <ID> — <title exactly as in spec>. Goal: <goal verbatim>

Repo: `<repo path>` (branch `<branch>`; base commit `<sha>`; HEAD `<sha>`; changes are `<change start>..HEAD` plus the working tree).

Files changed: <paths, each with (new) or (edited)>

Commands:
- <each command from the spec header, verbatim>

Relevant docs: <paths>

Return a verdict.
```

- Use the same template for re-verification. Never write "again", "round 2",
  what was fixed, or why.
- An environment workaround goes in as the command itself (e.g.
  `python -m jupyter` instead of `jupyter`), never as a note explaining it.
- **Never include your reasoning, justifications, confidence, or "I think this
  is correct."** That includes on re-verification: don't say what was fixed or
  argue against earlier findings. The review has to be objective.

Main verifier verdicts:
- **PASS**: go to step 3.
- **FAIL**: apply the listed fixes as new commits, each fix with a test that
  proves it, and run the full test suite. Add any design decision the spec
  didn't dictate to the subtask's **Doc deltas**, with why. Then re-verify
  (objectiveness check first, then the same main verifier via
  `SendMessage`).
- If you're certain a FAIL finding is not a bug, don't override the verifier.
  Stop and flag it to the user with evidence. Make no more commits until it's
  resolved.

Limits, per run of this loop:
- **3 objectiveness FAILs**: stop and flag it to the user with the latest
  objectiveness output. Don't send a 4th prompt.
- **3 main-verifier FAILs**: stop and flag it to the user with the main
  verifier's latest output. Don't run a 4th round and don't record a PASS.

## 3. Record the PASS

Commit any changes left in the working tree except the spec. Then add a
`## Verifications` section at the end of the spec if there is none, and append:

```
- <scope IDs> on `<branch>`: base `<change start>`, end `<HEAD sha>`
```

Commit the spec file alone, by explicit path, with
`docs(specs): record verification of <scope IDs>`. The subtasks count as
verified only from this commit.

## 4. Finish

Read by `execute`: hand the main verifier's agent ID back to `execute`, then
continue with its next step. Typed by a human: report the verdict, the fix
commits, and any new decisions and spec changes. Tell the user that
`/loopeng:sweep` has not run.
