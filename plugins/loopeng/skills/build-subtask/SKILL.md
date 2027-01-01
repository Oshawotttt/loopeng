---
name: build-subtask
description: Build one subtask of an approved spec test-first on the current branch with atomic commits, then mark it done. Does not verify it.
argument-hint: <path to an approved spec file> <subtask ID>
disable-model-invocation: true
---

# Loop engineering: build a subtask

Input when typed by a human: $ARGUMENTS

This skill builds exactly one subtask. Its caller owns iteration over subtasks
and verification.

Read `../../references/run.md`, relative to this skill's base directory, for
the terms and **Commit rules**. When `execute` reads this file, it supplies
the spec path and the subtask. Otherwise, follow **Direct invocation** there.
If the input names no subtask, stop and ask which one to build.

## 1. Check the subtask

If the subtask is already done, or a blocker in "Dependencies and blockers" is
not done, stop and say so.

## 2. Build

- Work on this subtask only: code + tests. Docs are updated once, by the sweep.
- Commit as you go, following **Commit rules**: each time a logical change is
  done and the tests pass, commit it. Keep the spec file out of these commits.
- Build test-first: call the Skill tool with "loopeng:tdd". Test only
  at the subtask's seams. Every acceptance criterion needs a test (or command)
  that proves it.
- Run typechecking and single test files often while building. Run the full
  test suite once before step 3. Use the spec header's **Commands**.
- Follow the subtask's **Decisions**, and the spec's **Out of scope** and
  **Interfaces** exactly. If one turns out impossible or wrong, stop and flag
  it to the user; don't work around it.
- You may update the spec file when the work shows it needs to change (e.g. its
  **Files** or **Seams**), as long as every Decision, Interface, Out of scope
  item and acceptance criterion still holds. Say what changed and add it to the
  doc deltas.
- If a test fails on a shared or environmental resource (`EADDRINUSE`, a
  database lock, a "database already exists" error, a locked temp file), wait
  briefly and rerun. Don't change code to work around it. If it keeps failing,
  stop and flag it to the user.
- Before step 3, add every design decision the spec didn't dictate to
  the subtask's **Doc deltas** in the spec file, one line each with why (or
  note there why it needs no doc). The diff shows what changed, not why, so
  this is the only record of the reason, and the sweep's report reads it.
- Before step 3, tick each acceptance criterion in the spec file that its
  test now proves. Every criterion must be ticked before step 3. If one
  can't be proved by a test or command, stop and flag it to the user.

## 3. Mark done

Commit any changes left in the working tree, then commit the spec file alone
(its ticked criteria and doc deltas) with
`docs(specs): complete <subtask title in lowercase>`. The subtask counts as
done only from this commit. Report each commit made for the subtask, hash and
message, one line each.

## 4. Finish

Read by `execute`: continue with its next step. Typed by a human: report the
commits made, the new decisions and spec changes, and the subtasks left. Tell
the user the subtask is not verified, and give them
`/loopeng:verification-loop <spec file> <subtask ID>`.
