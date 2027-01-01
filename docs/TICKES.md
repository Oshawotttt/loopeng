# Tickets

Audit of the loopeng workflow: findings first, then the decision tree they came from.

Paths starting with `skills/`, `agents/` or `references/` are relative to `plugins/loopeng/`. Line numbers match the working tree on 2026-12-31, including edits that were uncommitted then.

The main path (plan, execute, verify, sweep) holds together. The breakage is in resumed runs, partial runs and sweep fix rounds. Fix B1 to B6 first.

## Breaks

These paths give a wrong result or a false stop.

### B1: A skipped sweep can lose a subtask’s code from review

- [ ] Fixed
- **Problem**: Run `execute S1 --no-sweep`, then `execute S2`, then `execute S1` or a full run. The run base becomes the end of the S2 sweep, which is after S1’s code. S1 is in the sweep scope but its code is not in the diff.
- **Fix**: Use the run base only if every subtask being swept was completed after it. Otherwise use Base commit.
- **Checked**: Reproduced the diff in a test repo: it held only the spec file.
- **Where**: `skills/execute/SKILL.md:50-54, 98-102`

### B2: An unticked last subtask on a branch is never verified in that run

- [ ] Fixed
- **Problem**: The table says a check covers every earlier unverified subtask. Execute only looks in the current branch’s list, so the next branch’s check misses it. A resumed run may include it, so the result depends on whether you were interrupted.
- **Fix**: Set the scope to every done, unverified subtask in the run, not only the list.
- **Checked**: By reading. Orchestrate and README disagree with execute.
- **Where**: `skills/execute/SKILL.md:65-68, 85-86; skills/orchestrate/SKILL.md:89-92`

### B3: Orchestrate hands you a command that will refuse to run

- [ ] Fixed
- **Problem**: It sets an approved spec to `draft` first. If you ask for parallel branches, it stops and tells you to run `execute`, which rejects a draft. An unknown flag leaves the same draft behind.
- **Fix**: Check flags and the parallel request first. Change the status only when about to edit a plan.
- **Checked**: By reading.
- **Where**: `skills/orchestrate/SKILL.md:15-16, 23, 45-49; references/run.md:27-28`

### B4: Nothing owns a spec that is committed and then edited

- [ ] Fixed
- **Problem**: `pr-commands`, or `orchestrate` after a run, leaves the spec dirty. The start check allows it and the commit step ignores it. Branch switching can then fail, and the sweep’s clean-tree check stops with a false flag. Also, resuming from `main` can’t find the spec, because it was only committed on the feature branch.
- **Fix**: In Commit the spec, commit edits to an already tracked spec before switching. In Load the spec, if the file is missing, look for it on other branches and tell the user to switch.
- **Checked**: Reproduced both the failed checkout and the missing file.
- **Where**: `references/run.md:24-42; skills/pr-commands/SKILL.md:68; skills/sweep/SKILL.md:40-41; skills/execute/SKILL.md:82`

### B5: The sweep can’t message its verifier after a FAIL

- [ ] Fixed
- **Problem**: Fix rounds must continue the same `main-verifier` through `SendMessage`. The agent’s tool list doesn’t include it.
- **Fix**: Add `SendMessage` to `tools`.
- **Checked**: Tool is missing from the list. The failure itself is inferred: none of 5 past sweeps on this machine used it.
- **Where**: `agents/sweep-orchestrator.md:4, 48-60; skills/verification-loop/SKILL.md:54-60, 95-97`

### B6: Turning off sweep verification strands spec edits

- [ ] Fixed
- **Problem**: A fix that adds a design decision commits the spec “after PASS”. With Final sweep unticked there is no PASS, so the spec stays dirty. The docs step then sees a changed file that isn’t a doc and flags.
- **Fix**: Commit the spec at the end of the fix round, verified or not.
- **Checked**: By reading.
- **Where**: `agents/sweep-orchestrator.md:53-54, 61-62, 104-105`

## Gaps

These paths are undefined, inconsistent or surprising.

### G1: Only subset sweeps are recorded

- [ ] Fixed
- **Problem**: After a full run or a hand-typed sweep, running `execute` again repeats the entire sweep.
- **Fix**: Move the Sweeps entry into the sweep skill so every successful sweep writes one.
- **Checked**: By reading.
- **Where**: `skills/execute/SKILL.md:98-114; skills/sweep/SKILL.md:38-42`

### G2: Scope creep has no branch

- [ ] Fixed
- **Problem**: The reviewer reports it, but the orchestrator’s definition of a real defect leaves it out. A subset sweep can also see code from other unswept subtasks and report that as creep.
- **Fix**: Say what to do: remove it, or list it in the report. Tell the reviewer to ignore work belonging to other subtasks.
- **Checked**: By reading.
- **Where**: `agents/spec-reviewer.md:28-31; agents/sweep-orchestrator.md:72-74`

### G3: TDD asks for confirmation that execute never gives

- [ ] Fixed
- **Problem**: The `tdd` skill says to confirm seams with the user before any test. Execute runs unattended, and build may change Seams midway.
- **Fix**: Add one line: Seams in an approved spec count as confirmed.
- **Checked**: By reading.
- **Where**: `skills/tdd/SKILL.md:22-24; skills/build-subtask/SKILL.md:30-41`

### G4: Plan can approve a spec that execute refuses

- [ ] Fixed
- **Problem**: Orchestrate blocks approval on open external blockers. Plan only checks questions and assumptions.
- **Fix**: Use the same approval rule in both.
- **Checked**: By reading.
- **Where**: `skills/plan/SKILL.md:180-184; skills/orchestrate/SKILL.md:119-123; references/run.md:34`

### G5: Sweep fixes and docs all land on the last branch

- [ ] Fixed
- **Problem**: With stacked branches, a defect in the first PR is fixed in the last one. The first reviewer sees code already known to be wrong.
- **Fix**: Accept and document it, or have `pr-commands` add a note to the affected PRs.
- **Checked**: By reading. This is a design trade-off.
- **Where**: `skills/execute/SKILL.md:101-102`

### G6: No route back after you overrule a reviewer

- [ ] Fixed
- **Problem**: You can resolve a flag, but a resumed run uses a fresh reviewer that knows nothing of your ruling. It may raise the same finding again.
- **Fix**: Record the ruling as a Decision on the subtask before resuming. Reviewers already read those.
- **Checked**: By reading.
- **Where**: `skills/verification-loop/SKILL.md:98-100; skills/sweep/SKILL.md:43-46`

### G7: The third Spec round always flags

- [ ] Fixed
- **Problem**: Even if its fixes pass verification, the sweep stops before Standards and docs.
- **Fix**: Run one last review. Continue if clean, flag if not.
- **Checked**: By reading.
- **Where**: `agents/sweep-orchestrator.md:77-78`

### G8: Subset runs have no PR path

- [ ] Fixed
- **Problem**: They ignore the Branch plan, but `pr-commands` needs the planned branches to exist.
- **Fix**: State the limit in the README, or let it accept a branch name.
- **Checked**: By reading.
- **Where**: `skills/pr-commands/SKILL.md:19-21; skills/execute/SKILL.md:28-31`

## Redundant

These can be cut or merged.

### R1: The Spec loop repeats the main verifier

- [ ] Fixed
- **Problem**: Subtasks are checked against the spec, then the whole diff is checked again. Each Spec fix is verified and then reviewed once more.
- **Fix**: Do the open TODO item: one final main verifier over the whole task. This also removes G2 and G7.
- **Checked**: By reading.
- **Where**: `agents/sweep-orchestrator.md:64-78; docs/TODO.md:25`

### R2: The objectiveness check guards a fixed template

- [ ] Fixed
- **Problem**: The template forbids free text, and `main-verifier` already ignores steering. The check still costs one agent per round. Its forwarding mode is dead: nothing sends `TARGET AGENT`.
- **Fix**: Delete the forwarding mode now. I would drop the whole agent and keep Step 0 of `main-verifier`.
- **Checked**: Searched every md file for `TARGET AGENT`.
- **Where**: `agents/objectiveness-verifier.md:16-27, 53-65, 75-90; agents/main-verifier.md:41-46; skills/verification-loop/SKILL.md:63-89`

### R3: Decisions reach the docs-updater twice

- [ ] Fixed
- **Problem**: Plan makes every lasting Decision, Interface and Out of scope item a Doc delta. The updater then lists the originals and the deltas.
- **Fix**: List Doc deltas only, and use the originals as a cross-check.
- **Checked**: By reading.
- **Where**: `skills/plan/SKILL.md:75-80, 163-166; agents/docs-updater.md:36-38`

### R4: Guards for plans that are never written

- [ ] Fixed
- **Problem**: Plan always writes a Branch plan and orchestrate only writes chains. The “no Branch plan” and “fork” cases need a hand-edited or old spec.
- **Fix**: Keep the guard in execute. Drop the others.
- **Checked**: By reading.
- **Where**: `skills/plan/SKILL.md:112-123; skills/execute/SKILL.md:24-26; skills/orchestrate/SKILL.md:113; skills/pr-commands/SKILL.md:18, 39-42`

### R5: Stale or repeated wording

- [ ] Fixed
- **Problem**: “One per run” ignores New verifier after. Orchestrate adds Branch lines that plan already wrote, and never updates the run order in Dependencies. Direct invocation repeats the Scope and Base commit terms.
- **Fix**: Say replace instead of add, update the run order, and correct “one per run”.
- **Checked**: By reading.
- **Where**: `skills/verification-loop/SKILL.md:25; agents/main-verifier.md:3; skills/orchestrate/SKILL.md:68-74; skills/plan/SKILL.md:103-105; references/run.md:54-55`

### R6: Bookkeeping commits break your own message rules

- [ ] Fixed
- **Problem**: `commit-message` bans subtask IDs, but the verification and sweep records put them in `git log`.
- **Fix**: Use the subtask titles, or state the exception.
- **Checked**: By reading.
- **Where**: `skills/commit-message/SKILL.md:39-41; skills/verification-loop/SKILL.md:117-118; skills/execute/SKILL.md:112-113`

### R7: A new ADR rebuilds the whole docs map

- [ ] Fixed
- **Problem**: Any new doc triggers a full read of every mapped doc, even when the `docs/adr/` row already covers it.
- **Fix**: Run it only when no existing row covers the new file.
- **Checked**: By reading.
- **Where**: `agents/sweep-orchestrator.md:106-108; skills/generate-map/SKILL.md:35-41`

## Scenarios

The blocks each situation runs, in order.

### Simple task, one branch

1. **/loopeng:plan**: Draft, discuss, approve
2. **/loopeng:execute**: Full run, one branch in the plan
3. **Commit the spec**: Sets Base commit
4. **Per-subtask loop**: For each subtask, in order
5. **build-subtask**: Test-first, commit, mark done
6. **verification-loop**: One shared verifier, until PASS
7. **sweep**: Fresh context
8. **sweep-orchestrator**: Spec loop, Standards pass
9. **docs-updater**: Docs updated, then committed
10. **/loopeng:pr-commands**: Optional. Leaves the spec uncommitted

### Stacked branches

1. **/loopeng:plan**: Approve the spec
2. **/loopeng:orchestrate**: Split into a chain, tick checks, approve again
3. **/loopeng:execute**: Full run, for each branch in order
4. **Commit the spec**: First branch only
5. **Per-subtask loop**: Build and check this branch’s subtasks
6. **sweep**: Once, on the last branch
7. **Finding G5**: Fixes for early branches land on the last one
8. **/loopeng:pr-commands**: One PR per branch, plus `gh stack link`

### Some subtasks only

1. **/loopeng:execute**: IDs given, current branch, Branch plan ignored
2. **Commit the spec**: If not committed yet
3. **Per-subtask loop**: Only the given IDs
4. **sweep**: Only the given IDs, then a Sweeps entry
5. **Finding G8**: `pr-commands` may refuse, since planned branches don’t exist

### --no-sweep, sweep later

1. **/loopeng:execute**: S1 with `--no-sweep`
2. **Per-subtask loop**: S1 built and verified
3. **/loopeng:execute**: S2 with a sweep
4. **Finding B1**: Sweeping S1 later uses a base after S1’s code
5. **sweep**: Workaround: type `sweep <spec> S1`, which uses Base commit

### Verification fails

1. **verification-loop**: FAIL 1 or 2: fix, test, same verifier again
2. **verification-loop**: FAIL 3 or a disputed finding: STOP
3. **/loopeng:execute**: Run again after resolving it
4. **Per-subtask loop**: Done subtasks are not rebuilt
5. **verification-loop**: Fresh verifier, counters back to zero
6. **Finding G6**: It may raise the finding you overruled

### Resume a stopped run

1. **Load and check**: Must be on a branch that has the spec, with a clean tree
2. **Finding B4**: Fails from `main`, or if a dirty spec blocks a switch
3. **/loopeng:execute**: Finds the start branch
4. **Per-subtask loop**: Skips done and verified subtasks
5. **sweep**: Runs when every subtask is finished

### Sweep gets flagged

1. **sweep**: Starts the orchestrator
2. **sweep-orchestrator**: A disputed finding, 3 rounds, or a failed fix
3. **Finding G7**: Round 3 flags even when its fixes pass
4. **sweep**: STOP. Output shown verbatim, no sweep recorded
5. **/loopeng:execute**: Run again: nothing to build, sweep restarts from the top

### Step by hand

1. **build-subtask**: Type it once per subtask, on a feature branch
2. **Direct invocation**: Checks run each time
3. **verification-loop**: No IDs means every unverified done subtask
4. **sweep**: Needs every subtask in scope done
5. **Finding G1**: Not recorded, so a later `execute` sweeps again

### Parallel worktrees

1. **/loopeng:orchestrate**: Refuses parallel branches and stops
2. **Finding B3**: Spec is left as `draft`, so the next step fails
3. **/loopeng:plan**: Set the status back to `approved` by hand
4. **/loopeng:execute**: Trunk IDs on a feature branch
5. **/loopeng:execute**: Group IDs, one worktree per group

## Decision tree

`CALL` jumps to another block. `STOP` ends the whole run and returns to the user. `DONE` ends the block normally. Tags such as `[B1]` name a finding above.

### /loopeng:plan

You type it. Writes a draft spec and gets it approved. No code, no git writes.

```text
IF repo is unclear  (skills/plan/SKILL.md:16-18)
  STOP Ask which repo
RUN Read docs, code, git state. Read the glossary if there is one  (skills/plan/SKILL.md:31-35, 56-60)
IF on a feature branch  (skills/plan/SKILL.md:34-35, 125-127)
  RUN Branch plan = that branch, Based on none
ELSE on main/master
  RUN Branch plan = proposed new branch, based on the default branch
RUN Write docs/specs/<date>-<slug>.md as draft, as soon as subtasks can be split. Uncommitted  (skills/plan/SKILL.md:39-45, 62-176)
LOOP while any OPEN Qn or ASSUMED is left  (skills/plan/SKILL.md:46-55, 180-181)
  RUN Discuss, write the decision into the spec, remove the marker
IF user questions or pushes back  (skills/plan/SKILL.md:182-183)
  RUN Revise the spec, say what changed, keep waiting
ELSE IF user approves  (skills/plan/SKILL.md:184-194)  [G4]
  RUN Set Status: approved. External blockers are not checked here
  DONE Print the execute and orchestrate commands
```

### /loopeng:orchestrate

Optional. Edits the spec's Branch plan and Verifier plan, then approves again.

```text
IF no spec path  (skills/orchestrate/SKILL.md:15)
  STOP Ask which spec
IF status is approved  (skills/orchestrate/SKILL.md:15-16)  [B3]
  RUN Set it back to draft, before flags are checked
IF unknown flag  (skills/orchestrate/SKILL.md:23)
  STOP Say so
IF --branch, both flags, or no flag  (skills/orchestrate/SKILL.md:18-77)
  IF user wants parallel branches  (skills/orchestrate/SKILL.md:45-49)  [B3]
    STOP Tell them to use subset runs in worktrees. The spec is left as draft
  ELSE chain
    RUN Suggest one branch per subtask, group only when needed, prefactor on its own  (skills/orchestrate/SKILL.md:25-43)
    RUN Replace the Branch plan. Add Branch and Order lines to subtasks  (skills/orchestrate/SKILL.md:51-74)  [R5]
    IF spec already has a Verifier plan  (skills/orchestrate/SKILL.md:76-77)
      RUN Reorder its rows, keep the ticks
IF --verifier, both flags, or no flag  (skills/orchestrate/SKILL.md:79-113)
  RUN Start with every Verify after ticked and every New verifier after unticked. Suggest changes with reasons
  IF user unticks a branch's last subtask  (skills/orchestrate/SKILL.md:91-92)  [B2]
    RUN Warn that fixes will land on a later branch
  RUN Write the Verifier plan, including the Final sweep row
IF open question, assumption or external blocker  (skills/orchestrate/SKILL.md:119-123)
  IF it can be cleared now
    RUN Discuss and write the decision into the spec
  ELSE it can't
    STOP List it. Spec stays draft
IF user approves  (skills/orchestrate/SKILL.md:125-129)
  DONE Set approved, print the execute command
```

### /loopeng:execute

The main entry point. Owns branches and run order. Reads the other skills as files.

```text
CALL Load and check: Load and check the spec and repo  (skills/execute/SKILL.md:22)
IF no subtask IDs: full run  (skills/execute/SKILL.md:24-27)
  IF spec has no Branch plan  (skills/execute/SKILL.md:24-26)  [R4]
    STOP Tell user to run orchestrate
  IF first branch is the default branch  (skills/execute/SKILL.md:26-27)
    STOP Ask
ELSE subtask IDs given: subset run  (skills/execute/SKILL.md:28-31)
  IF an ID isn't in the spec
    STOP Say so
  IF on the default branch
    STOP Tell user to switch
IF flag other than --no-sweep  (skills/execute/SKILL.md:32-33)
  STOP Say so
IF spec has a Verifier plan  (skills/execute/SKILL.md:34-36)
  RUN Use its ticks
ELSE no Verifier plan
  RUN Verify after every subtask, one verifier for the run
IF full run  (skills/execute/SKILL.md:72-87)
  RUN Start branch = last existing branch whose earlier branches are all done, else the first  (skills/execute/SKILL.md:74-78)
  LOOP each branch from the start branch  (skills/execute/SKILL.md:80-87)
    IF branch exists  (skills/execute/SKILL.md:82)  [B4]
      RUN Switch to it
    ELSE it doesn't
      RUN Create it from its Based on branch
    IF first branch in the plan  (skills/execute/SKILL.md:84)
      CALL Commit the spec: Commit the spec
    CALL Per-subtask loop: List = this branch's subtasks. On the start branch, earlier branches' subtasks come first  (skills/execute/SKILL.md:85-86)  [B2]
ELSE subset run  (skills/execute/SKILL.md:89-92)
  CALL Commit the spec: Commit the spec on the current branch
  CALL Per-subtask loop: List = the given IDs, in run order
IF --no-sweep  (skills/execute/SKILL.md:96)
  RUN Skip to the report
ELSE IF every subtask in scope is in a counting Sweeps entry  (skills/execute/SKILL.md:98-99)
  RUN Skip the sweep and say so
ELSE sweep needed
  RUN Base = end of the latest counting Sweeps entry, else Base commit  (skills/execute/SKILL.md:50-54)  [B1]
  CALL sweep: On the current branch, which is the last branch of a full run  (skills/execute/SKILL.md:101-103)  [G5]
  IF subset run  (skills/execute/SKILL.md:105-114)
    RUN Append a ## Sweeps entry and commit it
  ELSE full run
    RUN Record nothing  (skills/execute/SKILL.md:105)  [G1]
DONE Report branches, subtasks, sweep report and unverified subtasks. No push  (skills/execute/SKILL.md:116-121)
```

### Load and check

Shared start for execute and every hand-typed execution skill.

```text
IF no spec path  (references/run.md:26)
  STOP Ask which spec
RUN Read the spec file  (references/run.md:27)  [B4]
IF status is not approved  (references/run.md:27-28)
  STOP Tell the user
IF anything but the spec is changed, staged or untracked  (references/run.md:32-33)
  STOP Tell user to commit or stash
IF only the spec is changed  (references/run.md:32)  [B4]
  RUN Continue with a dirty spec
IF external blocker still open  (references/run.md:34)  [G4]
  STOP Ask
```

### Commit the spec

Fixes the base commit that later diffs start from.

```text
IF spec not committed on this branch  (references/run.md:38-40)
  RUN Set Base commit to HEAD, commit the spec alone as docs(specs): add ... spec
ELSE IF committed, but no Base commit  (references/run.md:42)
  STOP Ask
ELSE already committed  (references/run.md:36-42)  [B4]
  RUN Do nothing, even when the file has uncommitted edits
```

### Per-subtask loop

Runs in your main session, one subtask at a time.

```text
LOOP each subtask in the list  (skills/execute/SKILL.md:61)
  IF not done (criteria not all ticked in the committed spec)  (skills/execute/SKILL.md:63-64)
    CALL build-subtask: Build it
  IF Verify after is ticked  (skills/execute/SKILL.md:65-68)
    IF the list has unverified subtasks up to here
      CALL verification-loop: Verify them together, reusing the run verifier if one exists
      IF New verifier after is ticked  (skills/execute/SKILL.md:46-48)
        RUN Drop the verifier ID. The next check spawns a fresh one
    ELSE all verified
      RUN Skip
  ELSE Verify after is unticked
    RUN Leave it for a later check in the same list  (skills/execute/SKILL.md:65-68)  [B2]
IF a build or a check stops  (skills/execute/SKILL.md:70)
  STOP Whole run stops. Run execute again to resume
```

### build-subtask

Builds one subtask test-first and marks it done. Called by execute or typed.

```text
IF typed by you  (skills/build-subtask/SKILL.md:15-18)
  CALL Direct invocation: Direct invocation checks
  IF no subtask ID
    STOP Ask which one
IF already done, or a blocker is not done  (skills/build-subtask/SKILL.md:22-23)
  STOP Say so
RUN Call the loopeng:tdd skill: failing test, code, pass, one seam at a time  (skills/build-subtask/SKILL.md:30-32; skills/tdd/SKILL.md:32-36)  [G3]
RUN Commit each logical change through loopeng:commit-message  (skills/build-subtask/SKILL.md:28-29; references/run.md:57-63)
IF pre-commit hook fails  (references/run.md:62-63)
  RUN Fix the cause, make a new commit. Never --no-verify
IF a Decision, Interface or Out of scope item is wrong or impossible  (skills/build-subtask/SKILL.md:35-37)
  STOP Flag it
ELSE IF Files or Seams need changing  (skills/build-subtask/SKILL.md:38-41)
  RUN Edit the spec and add a doc delta
IF test hits a busy port, lock or similar  (skills/build-subtask/SKILL.md:42-45)
  RUN Wait and rerun
  IF it keeps failing
    STOP Flag it
RUN Run the full test suite, add new decisions to Doc deltas, tick proven criteria  (skills/build-subtask/SKILL.md:33-34, 46-52)
IF a criterion can't be proved  (skills/build-subtask/SKILL.md:51-52)
  STOP Flag it
RUN Commit leftovers, then commit the spec as docs(specs): complete .... Now it counts as done  (skills/build-subtask/SKILL.md:54-60)
IF called by execute  (skills/build-subtask/SKILL.md:64)
  DONE Return to the subtask loop
ELSE typed by you  (skills/build-subtask/SKILL.md:64-67)
  DONE Report, and give the verification-loop command
```

### verification-loop

Checks done subtasks as one unit, fixes them, records the PASS.

```text
IF typed by you  (skills/verification-loop/SKILL.md:16-20)
  CALL Direct invocation: Direct invocation checks
  IF no IDs
    RUN Scope = every done subtask not yet verified
IF a subtask in scope is not done  (skills/verification-loop/SKILL.md:30)
  STOP List it
IF scope is empty  (skills/verification-loop/SKILL.md:30-31)
  STOP Say so
RUN Change start = the spec commit before the first in-scope completion, else base commit  (skills/verification-loop/SKILL.md:33-41)
LOOP until PASS  (skills/verification-loop/SKILL.md:43-106)
  RUN Fill the fixed prompt template  (skills/verification-loop/SKILL.md:63-89)
  RUN Spawn a fresh objectiveness-verifier (sonnet) to judge the prompt text  (skills/verification-loop/SKILL.md:47-53; agents/objectiveness-verifier.md:9-51)  [R2]
  IF prompt FAILs  (skills/verification-loop/SKILL.md:51-52, 103-104)
    IF 3rd prompt FAIL
      STOP Show its output
    ELSE 1st or 2nd
      RUN Remove the quoted lines and try again
  ELSE prompt PASSes  (skills/verification-loop/SKILL.md:53-60)
    IF a verifier ID exists
      RUN SendMessage to that main-verifier (opus)
    ELSE none yet
      RUN Spawn main-verifier, keep its ID
    RUN It reads the spec and changed files, runs tests, judges whether tests prove the goals  (agents/main-verifier.md:18-74)
    IF verdict PASS  (skills/verification-loop/SKILL.md:92)
      RUN Leave the loop
    ELSE IF certain the finding is not a bug  (skills/verification-loop/SKILL.md:98-100)  [G6]
      STOP Flag with evidence, no more commits
    ELSE IF 3rd FAIL  (skills/verification-loop/SKILL.md:105-106)
      STOP Show the verifier's output
    ELSE 1st or 2nd FAIL  (skills/verification-loop/SKILL.md:93-97)
      RUN Commit fixes with tests, run the full suite, add doc deltas, go round again
RUN Append a ## Verifications entry and commit the spec. Now it counts as verified  (skills/verification-loop/SKILL.md:108-119)  [R6]
IF called by execute  (skills/verification-loop/SKILL.md:123-124)
  DONE Hand back the verifier ID
ELSE typed by you  (skills/verification-loop/SKILL.md:124-126)
  DONE Report, and say sweep has not run
```

### sweep

A thin launcher. The work runs in a sweep-orchestrator agent with fresh context.

```text
IF typed by you  (skills/sweep/SKILL.md:12-14)
  CALL Direct invocation: Direct invocation checks
IF a subtask in scope is not done  (skills/sweep/SKILL.md:19-21)
  STOP List it
RUN Spawn sweep-orchestrator (opus) with the fixed prompt  (skills/sweep/SKILL.md:23-36)
CALL sweep-orchestrator: Spec loop, Standards pass, docs, report
IF STATUS: DONE  (skills/sweep/SKILL.md:40-42)
  IF working tree is not clean  (skills/sweep/SKILL.md:40-41)  [B4]
    STOP Flag it
  ELSE clean
    DONE Pass the report to execute or to you  (skills/sweep/SKILL.md:41-42)  [G1]
ELSE STATUS: FLAGGED  (skills/sweep/SKILL.md:43-46)  [G6]
  STOP Show output verbatim. A later sweep restarts from the top
```

### sweep-orchestrator

Runs inside the agent. It can't ask you anything, so STOP here means FLAGGED.

```text
IF base commit doesn't resolve, or the diff is empty  (agents/sweep-orchestrator.md:37-41)
  STOP FLAGGED
RUN List the files that document coding standards  (agents/sweep-orchestrator.md:42-44)
LOOP Spec loop, up to 3 rounds with defects  (agents/sweep-orchestrator.md:64-78)
  RUN Spawn spec-reviewer (opus): missing, partial, wrong, scope creep  (agents/sweep-orchestrator.md:68-71; agents/spec-reviewer.md:26-34)  [R1]
  IF no defects  (agents/sweep-orchestrator.md:72)
    RUN Leave the loop
  ELSE IF only scope creep reported  (agents/sweep-orchestrator.md:72-74; agents/spec-reviewer.md:29)  [G2]
    RUN Undefined. It is not in the list of real defects
  ELSE IF certain a finding is not a bug  (agents/sweep-orchestrator.md:73-74)  [G6]
    STOP FLAGGED with evidence
  ELSE real defects
    CALL Fix round: Fix and verify
    IF that was the 3rd round  (agents/sweep-orchestrator.md:77-78)  [G7]
      STOP FLAGGED, even though the fixes passed
RUN Standards pass, once: spawn standards-reviewer (opus)  (agents/sweep-orchestrator.md:80-87)
IF you agree with a finding  (agents/sweep-orchestrator.md:88-92)
  CALL Fix round: One fix round for all of them. No second review
ELSE disagree
  RUN List it with a reason in the report
RUN Spawn docs-updater (sonnet)  (agents/sweep-orchestrator.md:94-103)
CALL docs-updater: Update the docs
IF anything but doc files changed  (agents/sweep-orchestrator.md:104-105)  [B6]
  STOP FLAGGED
IF a doc file is new  (agents/sweep-orchestrator.md:106-108)  [R7]
  CALL /loopeng:generate-map: Run generate-map steps 1-4
IF docs changed  (agents/sweep-orchestrator.md:109-110)
  RUN Commit them in one commit
DONE STATUS: DONE, with only the differences from the approved spec  (agents/sweep-orchestrator.md:113-145)
```

### Fix round

Used by the Spec loop and the Standards pass, inside sweep-orchestrator.

```text
RUN Note HEAD, commit the fixes  (agents/sweep-orchestrator.md:48-51)
IF a fix made a new design decision  (agents/sweep-orchestrator.md:61-62)  [B6]
  RUN Add it to the spec's doc deltas, commit the spec after PASS
IF Final sweep row has Verify after unticked  (agents/sweep-orchestrator.md:53-54)  [B6]
  DONE Skip verification. No PASS ever happens
ELSE ticked, or no Verifier plan
  RUN Run verification-loop step 2 with a fresh main-verifier  (agents/sweep-orchestrator.md:52-57)
  IF PASS  (agents/sweep-orchestrator.md:58)
    DONE No Verifications entry is written
  ELSE IF FAIL, 1st or 2nd  (skills/verification-loop/SKILL.md:93-97)  [B5]
    RUN Fix, then SendMessage the same verifier
  ELSE 3rd FAIL, 3rd prompt FAIL, or a disputed finding  (agents/sweep-orchestrator.md:59-60)
    STOP FLAGGED
```

### docs-updater

Edits docs only, no commits. Moves lasting facts out of the spec.

```text
RUN Read the spec, diff and docs  (agents/docs-updater.md:24-32)
RUN List every non-transient spec item, plus uncovered items from the diff  (agents/docs-updater.md:34-44)  [R3]
LOOP each item  (agents/docs-updater.md:46-79)
  IF hard to reverse, surprising, and a real trade-off
    IF an ADR already records it  (agents/docs-updater.md:58)
      RUN Write nothing
    ELSE new or replacing
      RUN Write docs/adr/NNNN-slug.md, mark a replaced ADR superseded
  ELSE IF other lasting decision or out-of-scope item  (agents/docs-updater.md:61-67)
    RUN Write it as a fact in the matching doc
  ELSE IF term  (agents/docs-updater.md:68-69)
    RUN Glossary
  ELSE IF structure  (agents/docs-updater.md:70-71)
    RUN docs/ARCHITECTURE.md
  ELSE IF interface  (agents/docs-updater.md:72-73, 81-104)
    IF docs/contracts/ exists
      RUN File for that area. Create it and index it if none fits
    ELSE single file
      RUN docs/CONTRACTS.md
  ELSE anything else  (agents/docs-updater.md:74-79, 118-119)
    RUN Matching doc, the named md file, or leave it to the code
DONE Return files changed, coverage table and items not placed  (agents/docs-updater.md:121-136)
```

### Direct invocation

Used when you type build-subtask, verification-loop or sweep yourself.

```text
CALL Load and check: Load and check the spec and repo  (references/run.md:49)
IF on the default branch  (references/run.md:50-51)
  STOP Tell user to switch
CALL Commit the spec: Commit the spec  (references/run.md:52)
DONE Scope = all subtasks unless IDs are given. Base = Base commit  (references/run.md:54-55)
```

### /loopeng:pr-commands

Optional, after a run. Writes push and PR commands into the spec. Runs none.

```text
IF no spec path  (skills/pr-commands/SKILL.md:17)
  STOP Ask which spec
IF no Branch plan  (skills/pr-commands/SKILL.md:18)  [R4]
  STOP Say so
IF a planned branch is missing, or has an undone subtask  (skills/pr-commands/SKILL.md:19-21)  [G8]
  STOP List what's missing
LOOP each branch  (skills/pr-commands/SKILL.md:23-35)
  IF Based on is none
    RUN PR base = repo default branch
  ELSE based on another branch
    RUN PR base = that branch. If it is in the plan, body starts Read/merge <base> first.
  RUN Title from loopeng:commit-message, body of 1-2 lines
IF two or more branches, each based on the one before  (skills/pr-commands/SKILL.md:37-42, 59-66)
  RUN Add gh stack link
ELSE one branch, or a fork  (skills/pr-commands/SKILL.md:37-42)  [R4]
  RUN Plain PR commands
DONE Spec edited and left uncommitted  (skills/pr-commands/SKILL.md:68)  [B4]
```

### /loopeng:generate-map

Typed once before the first plan. The sweep also runs steps 1-4.

```text
RUN Find docs, drop those an agent never needs, read the rest in full  (skills/generate-map/SKILL.md:14-51)
IF CLAUDE.md doesn't exist  (skills/generate-map/SKILL.md:84)
  RUN Create it with only the map
ELSE IF map markers exist  (skills/generate-map/SKILL.md:72-74)
  RUN Replace the map, keep hand-added rows whose doc exists
ELSE IF a section already points to docs  (skills/generate-map/SKILL.md:75-76)
  RUN Fold its pointers into the map
ELSE neither
  RUN Insert after the project overview  (skills/generate-map/SKILL.md:77-79)
DONE No commit when typed. The sweep commits it with the docs  (skills/generate-map/SKILL.md:86-89; agents/sweep-orchestrator.md:109)
```

### /loopeng:generate-summary

Standalone. Builds a visual HTML page for people. Not part of a run.

```text
IF args name an .html file  (skills/generate-summary/SKILL.md:16-18)
  RUN Use it as the output
ELSE none named
  RUN docs/summary.html
IF docs/ARCHITECTURE.md is missing  (skills/generate-summary/SKILL.md:28-29)
  STOP Tell the user
IF output is missing or untracked  (skills/generate-summary/SKILL.md:55-70)
  RUN Write the full page. Draw diagrams with diagram-design
ELSE output exists  (skills/generate-summary/SKILL.md:72-87)
  IF no source doc changed since its commit
    RUN Leave it unchanged and say so
  ELSE sources changed
    RUN Edit only the affected sections
IF two docs contradict  (skills/generate-summary/SKILL.md:48-51)
  RUN List both under Doc conflicts
DONE No commit  (skills/generate-summary/SKILL.md:89-97)
```
