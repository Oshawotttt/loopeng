---
name: orchestrate
description: Suggest how to split a spec into a chain of branches and when to verify its subtasks, write the Branch plan and Verifier plan into the spec, and approve the spec once nothing blocks it.
argument-hint: <path to a spec file from /loopeng:plan> [--branch] [--verifier]
disable-model-invocation: true
---

# Loop engineering: plan branches and verification

Input: $ARGUMENTS

This skill only edits the spec file. It makes no commits and creates no
branches. `/loopeng:execute <spec file>` executes the plans it writes.

If no spec file is given, ask which one to use. Read the spec file. If its status
is `**Status:** approved`, change it to `**Status:** draft`.

Plans to write:
- `--branch`: the Branch plan only (steps 1-2).
- `--verifier`: the Verifier plan only (step 3).
- Neither flag, or both: both plans.

If the input has any other flag, stop and say so.

## 1. Suggest branches

The branches form a chain: each branch is based on the one before it. The first
branch is a new branch based on the starting branch, or the starting branch
itself unless that is the default branch. The starting branch is the current
branch, unless the user names another.

Order the subtasks so each one comes after its **Blocked by**, then cut that
order into branches. By default, each subtask gets its own branch. Suggest
putting subtasks on one branch only when a branch's tip wouldn't pass the full
test suite without the other subtask, or a reviewer couldn't judge one without
the other. Give the reason for each grouping.

Every branch must:

- pass the full test suite at its tip
- be a change a reviewer can judge in one sitting

A prefactor gets its own branch.

Branches never run in parallel. If the user wants independent groups of
subtasks on parallel branches, tell them to use subset runs instead and stop:
`/loopeng:execute <spec> <trunk IDs>` on a feature branch, then
`/loopeng:execute <spec> <group IDs>` in its own worktree per group,
branched from the trunk.

## 2. Write the Branch plan

Add this section to the spec, after **Dependencies and blockers**, replacing any
existing one:

```
## Branch plan

Starting branch: `<branch>`

| Order | Branch | Based on | Subtasks |
|---|---|---|---|
| <n> | `<branch>` | `<branch>` | <IDs, in order on the branch> |
```

List the rows in chain order. Each branch's **Based on** is the branch in the
row before it. The first branch's **Based on** is the starting branch, or `none`
when the first branch is the starting branch. Add these two lines to each
subtask, after **Blocked by**:

```
- **Branch**: `<branch>`
- **Order on branch**: <n>
```

If the spec has a **Verifier plan**, reorder its subtask rows to the new run
order and update their **Branch** cells, keeping each row's ticks.

## 3. Verifier plan

The Verifier plan says when the main verifier runs and when a fresh one takes
over. Order the rows by the run order: Branch plan order, then **Order on
branch**.

Start from the defaults: **Verify after** ticked on every row, **New verifier
after** unticked on every subtask row. Give a one-line reason for each tick you
suggest changing:

- **Verify after** (ticked): verify after this subtask. The check covers every
  subtask up to this one that is not yet verified.
- Always tick **Verify after** on each branch's last subtask. Otherwise that
  branch's fixes land on a later branch. If the user unticks it, say so.
- **New verifier after** (ticked): drop the current main verifier after this
  check. The next check spawns a fresh one. Suggest ticking it when the
  subtasks after it share little with the ones before, or when the verifier
  has read a lot. Tick it only where **Verify after** is ticked.
- **Final sweep** row: **Verify after** ticked verifies each of the sweep's
  code-review fix rounds, with a fresh main verifier per round. It has no **New
  verifier after** box. Subtasks left unverified before the sweep stay
  unverified: this row doesn't check them.

Add this section to the spec, after **Branch plan**, replacing any existing one:

```
## Verifier plan

| Order | Subtask | Branch | Verify after | New verifier after |
|---|---|---|---|---|
| <n> | <ID> | `<branch>` | [x] | [ ] |
| <n> | Final sweep | | [x] | |
```

The **Branch** column is empty when the spec has no Branch plan.

## 4. Present and wait

- Keep it a conversation. The user reads the spec in their own time, so don't
  repeat what's in it or what you've already asked.
- The spec can't be approved while anything blocks it: an `OPEN Qn` or `ASSUMED`
  marker, an **Open questions** entry, or an open external blocker under
  **Dependencies and blockers**. Discuss these with the user and write each
  decision into the spec. If a blocker can't be cleared now, list it and stop,
  leaving the spec as a draft.
- Once nothing blocks it, tell the user.
- Wait for approval. Questions, pushback or change requests are not approval:
  discuss them, revise the spec file, and say what changed.
- On explicit approval, set `**Status:** approved`.

Then stop and give the user the command to run: `/loopeng:execute <spec file path>`.
