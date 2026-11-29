---
name: execution
description: Use when implementing an approved tasks.md from /jy-sdd:elaboration into verified, reviewed code.
argument-hint: "Optional implementation guidance or task filter"
---

# SDD Execution

Turn an approved `tasks.md` into working, verified, reviewed code by running the **stock**
Spec-Kit skills with the dispatch rules below. This skill sequences, dispatches, loops, gates and
reports; the subagents write the code. The documentation half is `/jy-sdd:elaboration`.

- **Pipeline**: implement-and-converge loop → quality verification → `/code-review` → GATE 3
  (human review) → optional commit.
- **Delegates** each task by area to `backend-engineer`, `frontend-engineer` or `team-lead`, and
  verification to `quality-engineer`.
- **When**: a feature has an approved, analyzed `tasks.md` from `/jy-sdd:elaboration`.
- **Commits** only on explicit confirmation, following the repo's conventions; never pushes.

## User Input

```text
$ARGUMENTS
```

Consider the user input before proceeding (if not empty).

## Dispatch Rules (apply to every `speckit-implement` run)

When invoking `Skill speckit-implement`, add these instructions:

- **Read `design.md` and `test-design.md`** (if present) with the other design docs: they are the
  intended direction; deviations must be called out in the completion report.
- **Tests first**: a story's test tasks run before the implementation tasks that depend on them,
  even when both are `[P]`. Pass the Testing Rules below with every engineer dispatch.
- **Route each task by file path** using `.sdd.config.json` `areas[].root`. Areas may share a
  `root`: a file belongs to the area whose `include` globs (relative to `root`) match it, else to
  the area on that root without `include`.
  - All target files in one area → dispatch the engineer matching that area's `role` (`Agent`,
    `subagent_type: backend-engineer` for `role: backend`, `frontend-engineer` for
    `role: frontend`) with `AREA_ID: <id>`, FEATURE_DIR and the task(s). A `role` that is neither
    → dispatch `team-lead` instead.
  - Files spanning areas, or outside every area (`specs/`, root config, cross-cutting docs) →
    dispatch `team-lead` (`subagent_type: team-lead`) with FEATURE_DIR and the task(s). Pass
    engineers' `OPEN QUESTIONS` to `team-lead` when they need a cross-area decision.
- **Preserve dependency and `[P]` rules**: wait for a dispatched task before starting anything that
  depends on it; independent `[P]` tasks may be dispatched concurrently, even across areas.
- **Report block**: each subagent ends with the fixed block (`STATUS`, `COMPLETED`, `FAILED`,
  `FILES CHANGED`, `VERIFICATION`, `ASSUMPTIONS / DEVIATIONS`, `OPEN QUESTIONS`). **This thread**
  applies the `[X]` checkbox edits in `tasks.md` from `COMPLETED`; treat `FAILED` as failed tasks;
  a report without the block counts as `STATUS: partial` (check the files yourself).

## Testing Rules (pass to every engineer dispatch)

Include these in the dispatch prompt, with the task's TC-IDs and the path to `test-design.md`:

- Read `test-design.md`: the area's strategy and layer rows (§1-2), the task's TCs (§4), the
  reference unit test for each touched layer (§5), and test data and mocking (§6).
- Test task: write every listed TC, one test per TC, with its TC-ID in the test name or a comment.
  Run them and confirm they fail for the expected reason. A test that passes before the code exists
  is wrong.
- Assert the TC's "Then" observably. No assertion-free, skipped or snapshot-only tests.
- Follow the layer's reference test shape and fake only what its §2 row allows; never fake the unit
  under test.
- Behaviour added without a TC (a bug fix, an extra error path) gets a test too, reported under
  `ASSUMPTIONS / DEVIATIONS`. A TC that is untestable as written goes under `OPEN QUESTIONS`; never
  drop it silently.

## Workflow

### Step 1 — Preconditions

1. `.specify/` and `.sdd.config.json` must exist (else stop: run `/jy-sdd:init`). Read `areas` and
   `commitTags`.
2. Run the Spec-Kit prerequisites script that matches `.specify/init-options.json` `script` from
   the repo root and parse `FEATURE_DIR`:
   - `ps` → `.specify/scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks`
   - `sh` → `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`
3. Missing `tasks.md` or `plan.md` → stop; tell the user to run `/jy-sdd:elaboration`.
4. Record the starting point: `git status --short` and `git rev-parse HEAD`.

### Step 2 — Build Loop (max 3 iterations)

```
iteration = 1
loop:
  Skill speckit-implement $ARGUMENTS   # with the dispatch rules; quality verification deferred
  Skill speckit-converge               # appends any unbuilt work as new "- [ ]" tasks
  open = count of lines matching ^- \[ \] in FEATURE_DIR/tasks.md
  if open == 0 or iteration == 3: exit loop
  iteration += 1
then: Step 3, once for the whole feature
```

- Report one line per iteration (`iteration N: X tasks done, Y open`).
- If implement halts (failed sequential task, declined checklist gate) → stop looping, run Step 3
  on what exists, then go to GATE 3. Same if the verdict is still FAIL after its single fix pass.
  Never keep looping on a failure.
- Cap hit with tasks open → list them for GATE 3.

### Step 3 — Quality Verification (once, after the loop)

Pipelined per area, so one area's review overlaps another's work:

1. **Area lanes**: for each area that has tasks in this run, once all its tasks report
   `STATUS: done`, dispatch `quality-engineer` (`run_in_background: true`) with FEATURE_DIR,
   `SCOPE: <areaId>`, `MODE: fresh` and that area's engineer `VERIFICATION` lines.
2. **Per-lane fix pass**: on a FAIL verdict, route each production-code finding once to the engineer
   for that area's `role`, then re-dispatch that lane once with `MODE: delta`, the changed files and
   the findings addressed. Still failing → keep the findings for the report; no more loops.
3. **Integration**: after all tasks and lanes finish, dispatch `quality-engineer` once with
   `SCOPE: integration` (foreground, unless Step 4 runs `/code-review` alongside). It checks
   contracts across areas and files outside every area, and merges area reports into
   `FEATURE_DIR/quality-report.md`. Integration FAIL → route findings once, then re-dispatch
   `SCOPE: integration`, `MODE: delta` once.
4. **Single area**: only one area (or none) touched → a single `SCOPE: full` review replaces lanes
   and integration.

Every area-lane and `full` dispatch also includes these **test traceability rules**:

- Read `FEATURE_DIR/test-design.md`. For each in-scope TC, find the test that implements it (by
  TC-ID or name) and report it as acceptance-criteria evidence.
- A missing TC test, a skipped test, a test that doesn't assert the TC's "Then", or one that fakes
  more than its layer's §2 row allows (including the unit under test) is a finding.
- A P1 acceptance scenario with no passing test is a **major** finding and makes the verdict FAIL.
  Other gaps are minor.

The feature is done only when the verdict is PASS or PASS WITH NOTES.

### Step 4 — Code Review

Invoke `Skill code-review` on the diff since the HEAD recorded in Step 1 (read-only; may run
alongside the integration review). Show the findings; for correctness bugs ask (`AskUserQuestion`:
**Fix all**, **Pick which**, **Skip**). Route approved fixes by area exactly as in the Dispatch
Rules. Then re-dispatch `quality-engineer` once with `SCOPE: integration`, `MODE: delta` and the
files changed.

### Step 5 — GATE 3: Human Review

Present: quality verdict + `quality-report.md` path; code-review findings (fixed / skipped /
remaining); open tasks and iterations used; deviations from `design.md` and subagent assumptions;
files changed (`git status --short` vs Step 1). `AskUserQuestion`: **Approve**,
**Request changes**, **Abort**.

- **Approve** → Step 6.
- **Request changes** → append the feedback to `tasks.md` as new `- [ ]` tasks in a "Review
  follow-ups" phase (next free T-IDs), run one Step 2 iteration (with its Step 3), then GATE 3 again
  (max twice, then report and stop).
- **Abort** → stop; leave the tree as is.

### Step 6 — Offer Commit (only after Approve)

Propose, but do not run yet, commits following the repo's own conventions in `CLAUDE.md`:

- Split by area. Tag from `commitTags` plus the area's `tag` (e.g. `[ADD][BE] …`; `[IMP]` for
  changes to existing behaviour). If `CLAUDE.md` defines a different convention, it wins.
- Uncommitted `specs/<NNN-feature>/` → its own first commit (`[DOCS] add <feature-name> feature
  spec` unless `CLAUDE.md` says otherwise).
- Respect the repo's rule on commit trailers/attribution. Never push.
- Show each proposed commit's subject and files, then `AskUserQuestion`: **Commit as proposed**,
  **Edit messages**, **Don't commit**. Commit only on explicit confirmation.

## Completion Report

- Feature directory, iterations used, open-task count
- Quality verdict + `quality-report.md` link; code-review summary
- Commits created (or "not committed")
- Next step: `/clear` before the next feature

## Done When

- [ ] Build loop finished (0 open tasks, or cap/failure reported)
- [ ] `quality-report.md` reflects the final code
- [ ] `/code-review` ran; findings handled or explicitly skipped
- [ ] GATE 3 answered; commit offered only after approval; nothing pushed
