---
name: execute
description: Execute an approved spec's Branch plan as a chain of local branches, or a named subset of its subtasks on the current branch, with no push or PR.
argument-hint: <path to an approved spec file> [subtask IDs] [--no-sweep]
disable-model-invocation: true
---

# Loop engineering: run a spec

Input: $ARGUMENTS

This skill owns the git hygiene and the run order. Read these files, relative
to this skill's base directory, and follow them when a step names them:

- `../../references/run.md`
- `../build-subtask/SKILL.md`
- `../verification-loop/SKILL.md`
- `../sweep/SKILL.md`

## 1. Prepare

1. Follow **Load the spec** and **Check the repo**.
2. Set the scope:
   - **Full run** (no subtask IDs given): scope is every subtask. If the spec
     has no **Branch plan**, stop and tell the user to run
     `/loopeng:orchestrate <spec file>`. If the first branch in the Branch
     plan is the default branch, stop and ask.
   - **Subset run** (subtask IDs given): scope is those IDs. If an ID isn't
     in the spec, stop and say so. The run ignores the Branch plan and works
     on the current branch. If that is the default branch, stop and tell the
     user to switch.
3. Sweep: every run sweeps unless `--no-sweep` is given. If the input has any
   other flag, stop and say so.
4. Read the spec's **Verifier plan**. If it has none, treat every subtask as
   ticked **Verify after** and unticked **New verifier after**: verify each
   subtask, with one verifier for the run.

## 2. Execute

Track the subtasks in scope in the task list, in run order. Mark a subtask
complete once it is done and, if its **Verify after** is ticked, verified. Run
them yourself, serially, in this session.

**Run verifier**: the main verifier the next verification loop uses. The first
verification loop spawns it. Keep its agent ID and pass it to every later
verification loop. After a check whose row has **New verifier after** ticked,
drop the ID, so the next verification loop spawns a fresh one. Never pass it to
the sweep.

A **Sweeps** entry counts only if its **end** commit is an ancestor of `HEAD`
(entries from sibling branches don't).

**Run base**: the **end** commit of the latest counting **Sweeps** entry. If
there is none, the spec's **Base commit**.

### Build and verify a list of subtasks

Both kinds of run use these steps on a list of subtasks. Skip the
direct-invocation steps of both skills.

For each subtask in the list, in order:

1. If it is not done, run the build-subtask skill with the spec path and the
   subtask.
2. If its **Verify after** is ticked, run the verification-loop skill with the
   spec path, the spec's **Base commit** and the run verifier's agent ID (if
   one exists yet). The scope is every subtask in the list up to this one that
   is not verified. If there are none, skip it.

If a build or a verification loop stops, the run stops with it.

### Full run

Find the **start branch**: the last branch in the Branch plan that exists and
whose committed spec (`git show <branch>:<spec path>`) shows every subtask of
the branches before it as done. If there is none, it is the first branch.
Never commit on a branch before the start branch: later branches are already
built on it and would miss the commit.

For each branch in the Branch plan, in order, from the start branch:

1. Switch to the branch if it exists. Otherwise create it from its **Based on**
   branch.
2. On the first branch in the plan, follow **Commit the spec**.
3. Build and verify this branch's subtasks, by **Order on branch**. On the
   start branch, put the subtasks of the branches before it first in the list.
4. Continue to the next branch without pausing.

### Subset run

1. Follow **Commit the spec**.
2. Build and verify the subtasks in scope, in the spec's run order.

## 3. Sweep

Skip this step if step 1 said not to sweep.

Sweep scope: the subtasks in scope that are not listed in a counting **Sweeps**
entry. If none are left, skip the sweep and say so.

On the current branch (the last branch on a full run), run the sweep skill with
the spec path, the sweep scope and the run base. Skip its direct-invocation
steps. If the sweep stops, the run stops with it.

On a subset run, then record the sweep in the spec. Add a `## Sweeps` section
at the end of the spec if there is none, and append:

```
- <sweep scope IDs> on `<branch>`: base `<run base>`, end `<HEAD sha>`
```

Commit the spec file alone, by explicit path, with
`docs(specs): record sweep of <sweep scope IDs>`. The next run that branches
from here uses that end commit as its run base.

## 4. Finish

Report each branch and its subtasks, in order, then the sweep's report (or that
no sweep ran). List the subtasks in scope that are not verified, if any. If no
sweep ran either, say that nothing independent has checked them. End with
the last branch's name.
