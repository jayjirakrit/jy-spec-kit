---
name: elaboration
description: Use when starting a new feature from a description, or resuming the active one, through spec, plan and tasks.
argument-hint: "Feature description (or empty to continue the active feature)"
---

# SDD Elaboration

Take a feature from a natural-language description to a reviewed, analyzed `tasks.md` by running
the **stock** Spec-Kit skills (`speckit-*`, installed by `specify init`) in order, with the
delegation rules below. Each step is the named skill, invoked with the `Skill` tool, and its
instructions are followed in full. The code half of the cycle is `/jy-sdd:execution`.

- **Pipeline**: specify → clarify → GATE 1 (spec review) → plan → GATE 2 (plan review) → tasks →
  analyze.
- **Delegates** spec writing to `business-analyst` and design to `solution-architect`.
- **When**: with a feature description to start a new feature, or with no arguments to resume the
  active feature.
- **Writes** only Markdown in the feature's `specs/` directory; never touches source code or commits.

## User Input

```text
$ARGUMENTS
```

Consider the user input before proceeding (if not empty).

## Preconditions

- `.specify/` (Spec-Kit installed) and `.sdd.config.json` exist. If either is missing, stop and
  tell the user to run `/jy-sdd:init`.
- Read `.sdd.config.json`: `areas`, `requireContracts`, `commitTags`.

## Scope Rule (non-negotiable)

- Write **only** Markdown inside the active feature directory `specs/<NNN-feature>/` (plus
  `.specify/feature.json`, which the Spec-Kit scripts maintain).
- Never create or edit files under any area `root`, or anywhere else. If a step seems to need code,
  capture it as a snippet in `design.md` (the only artifact allowed to hold implementation code).
- Do not commit.

## Workflow

### Step 0 — Resume Detection

1. Read `.specify/feature.json` (if it exists) for the active `feature_directory`.
2. `$ARGUMENTS` non-empty → new feature at Step 1.
3. `$ARGUMENTS` empty:
   - No active feature or no `spec.md` → ask the user for a feature description.
   - Otherwise resume at the first missing artifact: no `plan.md` → Step 4 (GATE 1); no `tasks.md`
     → Step 6 (GATE 2); `tasks.md` present → Step 8. Say which step and why.

### Step 1 — Specify

Invoke `Skill speckit-specify` with `$ARGUMENTS`, adding this instruction: *"After creating the
feature directory, spec file and `.specify/feature.json` (steps 1-3), do NOT write the spec
inline. Dispatch one `Agent` call with `subagent_type: business-analyst` giving it SPEC_FILE, the
feature directory, the resolved spec-template path and the full feature description. If its
report's OPEN QUESTIONS is not `none`, ask the user all of them at once (max 3, its suggested
answers as options) and re-dispatch it with the answers."*

### Step 2 — Clarify

Invoke `Skill speckit-clarify`. Skip only if `spec.md` has no `[NEEDS CLARIFICATION]` markers and
clarify's own scan finds no high-impact ambiguity; say so in one line.

### Step 3 — Checklist (optional)

Only if `$ARGUMENTS` explicitly asks for an extra domain (e.g. "security"), invoke
`Skill speckit-checklist <domain>`. Otherwise skip silently.

### Step 4 — GATE 1: Review Spec (human)

Present the path to `spec.md`, any `checklists/*.md`, and a 5-10 line summary (user stories with
priorities, FR and SC counts, assumptions). `AskUserQuestion`: **Approve**, **Revise**, **Abort**.

- **Approve** → Step 5.
- **Revise** → re-run `speckit-specify` (or `speckit-clarify` for ambiguity feedback) with the
  feedback, then GATE 1 again.
- **Abort** → stop and report what exists.

### Step 5 — Plan

Invoke `Skill speckit-plan`, adding this instruction: *"Execute Phases 0 and 1 by dispatching one
`Agent` call with `subagent_type: solution-architect`, giving it FEATURE_SPEC, IMPL_PLAN,
SPECS_DIR, BRANCH and any guidance. It writes `plan.md`, `research.md`, `data-model.md`,
`contracts/*.md`, `quickstart.md`, `design.md` and `test-design.md` directly. Wait for it to
finish both phases."*

The dispatch message must also include these rules:

- **`design.md`**: built from `.specify/templates/design-template.md`, 250-400 lines, one 10-40
  line snippet per key file, the only artifact allowed to hold implementation code. Each key file
  gets a "Tests" line of TC-IDs instead of test tables.
- **`test-design.md`**: built from `.specify/templates/test-design-template.md`: test strategy,
  coverage target and layers per area (level, what each fakes, existing test to follow), a coverage
  matrix from spec items to TC-IDs, test cases as Given/When/Then rows grouped by area → layer →
  test file, one 10-30 line reference unit test per layer implementing a real TC, and the test data
  and mocking strategy.
  - Every P1 acceptance scenario, behavioural FR and contract error case gets a TC; untested edge
    cases are listed with a reason.
  - Each test-file block becomes one test task, so test file paths are real paths in the area's
    layout.
  - Only the reference test per layer is code; never full test suites.
  - List `test-design.md` in the report's COMPLETED field.
- **Contracts**: if `requireContracts` is true, `contracts/` is **mandatory**: one
  `contracts/<resource>-api.md` per interface the feature adds or changes between areas, built from
  `.specify/templates/contracts-template.md` (delta contract if extending an existing one), and
  `plan.md`'s "API Contracts" section lists one line per contract. If false, write contracts only
  where areas communicate.
- **Areas**: the ids in `.sdd.config.json`; design and contracts must respect each area's
  Technology Standards subsection in the constitution.

### Step 6 — GATE 2: Review Plan, design.md and test-design.md (human)

Present paths to `plan.md`, `design.md`, `test-design.md` and `contracts/`, plus approach, key
decisions, risks, open questions, constitution-check notes, and test coverage in one line (TC count
per area and layer, coverage target, P1 scenarios without a TC, items listed under "Not tested in
code"). `AskUserQuestion`: **Approve**, **Revise**, **Abort**.

- **Approve** → Step 7.
- **Revise** → re-run `speckit-plan` with the feedback, then GATE 2 again.
- **Abort** → stop and report what exists.

### Step 7 — Tasks

Invoke `Skill speckit-tasks`, adding: *"Also read `design.md` and align task file paths with it.
Every task names the file path(s) it touches so they can be routed to an area. Tests are
mandatory, overriding the template's 'OPTIONAL' marker: read `test-design.md` and create one test
task per test file in its §4, in that user story's 'Tests' subsection, before the implementation
tasks it covers. Each test task names the test file, lists its TC-IDs, and has `Verify: tests
exist and fail before implementation`. Implementation tasks that make them pass depend on it."*

### Step 8 — Analyze

Invoke `Skill speckit-analyze`, skipping its step 8 (offer remediation). Also check test coverage:
a P1 acceptance scenario with no TC in `test-design.md`, or a TC with no test task in `tasks.md`,
is CRITICAL.

- CRITICAL findings → list them, recommend the concrete fix, and state that `/jy-sdd:execution`
  should not start until they are resolved.
- Otherwise summarize HIGH/MEDIUM counts in one line.
- Edit nothing automatically.

## Excluded on Purpose

`speckit-constitution` (project governance) and `speckit-taskstoissues` (external side effect) are
run by hand, never from this skill.

## Completion Report

- Feature directory and artifacts written; gate outcomes; analyze metrics
- Next steps: optionally commit the spec alone (`[DOCS] add <feature-name> feature spec`, only
  `specs/<NNN-feature>/`), `/compact keep feature <NNN> dir, analyze findings`, then
  `/jy-sdd:execution`

## Done When

- [ ] `spec.md` approved at GATE 1; `plan.md` + `design.md` + `test-design.md` approved at GATE 2
- [ ] `tasks.md` generated and the analyze report shown
- [ ] No files outside `specs/<NNN-feature>/` and `.specify/feature.json` changed
