---
name: intent
description: Use when a feature starts from a rough idea and its business intent must be pinned down with the user before /jy-sdd:elaboration or /speckit-specify writes spec.md.
argument-hint: "Rough idea or pain point (or empty to resume)"
---

# SDD Intent

## User Input

```text
$ARGUMENTS
```

Interview the user until you share an understanding of the business need, then record it in
`intent.md` so `speckit-specify` can write `spec.md` with few or no `[NEEDS CLARIFICATION]`
markers. Reply in the user's language (Thai or English); keep the file in English except Thai
domain terms the user used.

## Rules

- Business language only: who, what, why, rules, outcomes. No models, fields, XML, APIs or code.
  Technical detail the user volunteers goes under "Parked Technical Notes" for plan.
- Write only `intent.md` and `.specify/feature.json`. No `spec.md`, no source code, no commit.
- Never silently assume. An unanswered branch is an Open Question, not a guess.

## Step 0 — Resume or start

Read `.specify/feature.json`. If `$ARGUMENTS` is empty and its directory has an `intent.md`
without `Status: Confirmed`, resume there; if Confirmed, go to Step 4. If there is nothing to
resume, ask the user for the idea.

## Step 1 — Grill the design tree

Map the idea as a **design tree**: each decision branches into the decisions that hang off it.
Typical branches: problem and value, actors and permissions, trigger and flow, business rules,
data and outputs, exceptions, scope (in/out), volume and timing, wording and notifications.

Work it in **rounds**. The **frontier** is every decision whose prerequisites are already
settled. Ask the whole frontier in one round, then wait for the answers. A question that depends
on another open question in the same round belongs to a later round. Each answer reshapes the
tree: recompute the frontier and ask the next round.

Format each question:

```
❓ **Q1** - **<title>**: <body, with options if useful>

➡️ <your recommended answer>
```

Separate questions with `---`. Word each so "yes" accepts your recommendation.

**Facts are your job, not the user's.** If a question needs a fact from the repo (existing
behaviour, roles/groups, overlapping specs under `serichai-odoo/specs/`, terms in `CLAUDE.md`,
`.specify/memory/constitution.md`), dispatch a sub-agent with a fresh context to find it. Don't
block: only questions downstream of that fact wait; ask the rest of the frontier now. The
*decisions* are the user's.

Done grilling when the frontier is empty: every branch visited, nothing assumed silently.

## Step 2 — Write `intent.md`

Resolve the feature directory as `speckit-specify` step 3 does (2-4 word short name, numbering
from `.specify/init-options.json`), reusing the one in `.specify/feature.json` if it has no
`spec.md`; update `.specify/feature.json`. Omit sections that don't apply.

```markdown
# Intent Brief: [FEATURE NAME]

**Status**: Draft | Confirmed
**Date**: [YYYY-MM-DD]

## Problem & Value
## Actors & Roles        (actor | can | cannot)
## Scope                 (in must-have / in nice-to-have / out)
## Business Flow         (trigger → steps → end state)
## Business Rules        (BR-1... one testable statement each)
## Information & Outputs
## Exceptions & Edge Cases
## Success Measures      (measurable, technology-agnostic)
## Assumptions           (answers the user accepted from your recommendations)
## Open Questions        (max 3 critical, each with a recommended default)
## Parked Technical Notes
```

## Step 3 — Confirm

Summarize in 6-10 lines with the path to `intent.md`. Do not proceed until the user confirms
you reached a shared understanding. On confirmation set `Status: Confirmed`; on feedback, update
and grill the affected branches again.

## Step 4 — Hand off

Tell the user the next command and offer to run it:

- Plain Spec Kit: `Skill speckit-specify` with *"Specify the feature in `<feature_dir>/intent.md`.
  Use `SPECIFY_FEATURE_DIRECTORY=<feature_dir>` (already exists). Treat the brief as the source of
  truth: Problem → intro, Flow → User Scenarios, Rules → Functional Requirements, Success
  Measures → Success Criteria. Don't copy Parked Technical Notes."*
- jy-sdd: `/jy-sdd:elaboration` with the same sentence; the `business-analyst` agent reads
  `intent.md` first.
