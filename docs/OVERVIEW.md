# jy-sdd Technical Overview: SDD and AIDLC

This document explains the concepts behind the `jy-sdd` plugin: what spec-driven development (SDD) is,
how the AI-Driven Development Life Cycle (AIDLC) relates to it, and how the plugin turns both into a
repeatable workflow. For install steps see the [README](../README.md).

> Status: plugin v0.2.1, an untested skeleton (see README "Status"). The AIDLC mapping in section 3 is our
> interpretation of the published model, not an official implementation of it.

## 1. Spec-Driven Development (SDD)

SDD makes the **specification the source of truth** and code a derived artifact. Instead of prompting an AI
agent to "build X" and iterating on code, the team writes and reviews a chain of documents first:

| Artifact | Question it answers | Written in |
|---|---|---|
| `spec.md` | What and why? (user stories, requirements, success criteria) | Business language only |
| `plan.md`, `research.md`, `data-model.md` | How, at a technical level? | Technical language |
| `contracts/*.md` | What is the exact interface between areas? | Technical, precise |
| `design.md` | What do the key files look like? (review aid) | Code snippets |
| `test-design.md` | How is each requirement proven? (TC-IDs, Given/When/Then) | Test cases |
| `tasks.md` | What is the ordered work list? (tests first) | Task list |

Each artifact is derived from the previous one, so a reviewer can catch a wrong turn at the cheapest point:
before code exists.

[GitHub Spec-Kit](https://github.com/github/spec-kit) provides the stock commands for this chain
(`speckit-specify`, `-clarify`, `-plan`, `-tasks`, `-analyze`, `-implement`, `-converge`). `jy-sdd` wraps them;
it does not fork them.

## 2. AI-Driven Development Life Cycle (AIDLC)

AIDLC is a methodology in which AI is a central collaborator across the whole life cycle, not a code
autocomplete. Its recurring ideas:

- **Phases**: *Inception* (decide what to build and why), *Construction* (design and build), *Operations*
  (deploy and run).
- **AI plans, humans validate**: the AI proposes plans and artifacts, and people approve them at explicit
  checkpoints before the next phase starts.
- **Short, reviewed cycles** instead of long, unreviewed generation runs.
- **Context is explicit**: decisions live in durable documents the AI re-reads, not in chat history.

## 3. How jy-sdd maps SDD onto AIDLC

SDD supplies the **artifacts**; AIDLC supplies the **rhythm and human checkpoints**. The plugin joins them:

| AIDLC idea | jy-sdd realisation |
|---|---|
| Inception | `/jy-sdd:elaboration`: specify, clarify, **GATE 1** (spec review) |
| Construction: design | same skill: plan + `design.md` + `test-design.md`, **GATE 2** (plan review), tasks, analyze |
| Construction: build and verify | `/jy-sdd:execution`: implement ⇄ converge loop, quality review, `/code-review`, **human gate** |
| Operations | **Not covered.** Deployment, monitoring and incident feedback are out of scope |
| Human validation | Three `AskUserQuestion` gates: Approve / Revise / Abort |
| Explicit context | Markdown under `specs/<NNN-feature>/`, `.sdd.config.json`, the constitution; a hook restores them after `/compact` |
| AI roles | Six subagents, each with a narrow remit (section 5) |

```
 INCEPTION / DESIGN                          CONSTRUCTION
 /jy-sdd:elaboration                         /jy-sdd:execution
 ┌─────────┐  ┌────────┐       ┌──────┐      ┌────────────┐   ┌───────────┐  ┌──────┐
 │ specify │→ │clarify │→ GATE1│ plan │→GATE2│ tasks      │→  │ implement │→ │review│→ GATE 3 → commit?
 │  (BA)   │  │        │ spec  │ (SA) │ plan │ (tests 1st)│   │ ⇄ converge│  │ (QE) │
 └─────────┘  └────────┘       └──────┘      │ + analyze  │   │ (engineers)│ └──────┘
                                              └────────────┘   └───────────┘
 Writes only specs/<NNN>/*.md                 Writes code; routed by area
```

Key property: **elaboration never touches source code** (its scope rule), and **execution never starts until
the analyze step has no CRITICAL findings**. The boundary between the two halves is a clean, committable
`specs/` directory.

## 4. Core design principles

1. **Thin wrapper over stock Spec-Kit.** Spec-Kit stays pinned and unmodified. The plugin only adds
   orchestration (skills), roles (agents), guardrails (hooks) and stack facts (profiles).
2. **Three strictly separated layers** keep it stack-agnostic:
   - *Core* (`agents/`, `skills/`, `hooks/`): no stack words. `/jy-sdd:doctor` greps for them.
   - *Profile* (`profiles/<name>/`): default areas, lint and gate commands, permissions, template overrides.
   - *Repo config* (`.sdd.config.json`): repo-owned list of `areas`, `protected` paths, `commitTags`.
3. **Business language and technical language are separated.** The business-analyst writes `spec.md`
   without implementation detail; only `design.md` may contain implementation code.
4. **Tests are designed before code.** `test-design.md` assigns a TC-ID to each P1 scenario, behavioural
   requirement and contract error case. Test tasks run first and must fail for the right reason before
   implementation. The quality-engineer traces every TC to a passing test.
5. **Areas, not stacks.** Work is routed by file path to an *area* (`root`, `role`, `gates`). Adding a
   frontend, a second backend or a mobile client is a config change, not a code change.
6. **Bounded loops and fail-stop.** The build loop caps at 3 iterations, fix passes run once, and a failure
   ends the loop and goes to a human rather than retrying indefinitely.

## 5. Components

### Skills (entry points)

| Skill | Purpose |
|---|---|
| `/jy-sdd:init` | Install Spec-Kit if missing, choose a profile, write `.sdd.config.json`, copy templates and the permission baseline |
| `/jy-sdd:elaboration` | The documentation half (specify → analyze) with two review gates |
| `/jy-sdd:execution` | The code half (implement → quality → review → gate → optional commit) |
| `/jy-sdd:doctor` | Read-only setup health check |

### Agents (roles)

| Agent | Owns | Must not |
|---|---|---|
| `business-analyst` | `spec.md` and requirements checklist | Write plans or code |
| `solution-architect` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `design.md`, `test-design.md` | Write `spec.md` or production code |
| `backend-engineer` / `frontend-engineer` | Tasks inside one area of the matching `role` | Edit protected paths or other areas |
| `team-lead` | Tasks spanning areas or outside all areas; contract alignment; resolving `OPEN QUESTIONS` | Take over single-area work |
| `quality-engineer` | Acceptance verification, diff review, gates, `quality-report.md` | Edit code or write tests (read-only) |

Every engineer ends with a fixed report block (`STATUS`, `COMPLETED`, `FAILED`, `FILES CHANGED`,
`VERIFICATION`, `ASSUMPTIONS / DEVIATIONS`, `OPEN QUESTIONS`). The orchestrating thread, not the subagent,
ticks `tasks.md` checkboxes from it.

### Hooks (guardrails, driven by `.sdd.config.json`)

| Hook | Event | Effect |
|---|---|---|
| `guard-protected.mjs` | PreToolUse (Edit/Write) | Blocks edits to `protected` globs (exit 2) |
| `lint-area.mjs` | PostToolUse (Edit/Write) | Runs the owning area's lint command on the edited file |
| `compact-context.mjs` | SessionStart (compact) | Restores active feature context after `/compact` |

### Templates and profiles

Plugin-level defaults: `spec-template`, `design-template`, `test-design-template`, `contracts-template`.
Profiles are composable. An *area profile* (`backend/fastapi`, `frontend/angular`, `frontend/react`)
supplies one area's gates, lint, permissions, `knowledge.md` and `constitutionNotes`, and may override
templates. `blank` has no areas and
asks interactively.

## 6. Where humans stay in the loop

| Gate | After | Reviewer decides |
|---|---|---|
| GATE 1 | `spec.md` (+ checklists) | Is this the right thing to build? |
| GATE 2 | `plan.md`, `design.md`, `test-design.md`, `contracts/` | Is the approach, interface and test coverage sound? |
| GATE 3 | Quality verdict, code-review findings, deviations | Ship it? Then offer commit (never push) |

Approving at each gate is cheap when the artifact is small and readable, which is why the templates
emphasise tables, size limits (`design.md` is 250-400 lines) and one snippet per key file.

## 7. Known limits

- Operations phase (deploy, observe, feed back into specs) is not modelled.
- Not yet run end to end in a live install; `${CLAUDE_PLUGIN_ROOT}` expansion and skill loading are unverified.
- Quality depends on a well-kept constitution (`.specify/memory/constitution.md`); the plugin enforces
  reading it but does not write it.

---

# Suggested documentation plan

Ordered by value to a new adopter. Each item lists audience, content and source of truth, so docs stay
derivable from the repo and do not drift.

| # | Document | Audience | Content | Derive from |
|---|---|---|---|---|
| 1 | **Getting Started** (`docs/GETTING-STARTED.md`) | New user | Install, `init`, `doctor`, first feature end to end with a tiny worked example and real artifact excerpts | README, `skills/init`, a recorded dry run |
| 2 | **Architecture** (`docs/ARCHITECTURE.md`) | Contributors, tech leads | Three-layer model, skill → agent dispatch, data flow between artifacts, hook lifecycle, config resolution, sequence diagrams for both skills | `skills/*`, `agents/*`, `hooks/*` |
| 3 | **Usage Guide / Playbook** (`docs/GUIDE.md`) | Daily users | How to run each gate, how to answer Revise/Abort, resume rules, handling `OPEN QUESTIONS`, multi-feature workflow, `/compact` and `/clear` etiquette | Both SKILL.md files |
| 4 | **Configuration Reference** (`docs/CONFIG.md`) | Repo owners | Every `.sdd.config.json` field (areas, lint, gates, protected, requireContracts, commitTags), defaults, validation rules, examples; ideally with a JSON Schema | `hooks/config.mjs`, profiles |
| 5 | **Spec-Kit Integration** (`docs/SPEC-KIT.md`) | Maintainers | Pinned version, which stock skills are called and with what injected instructions, what is excluded (`constitution`, `taskstoissues`), script flavour (`ps` vs `sh`), upgrade procedure | `skills/*`, `init` |
| 6 | **Writing a Profile** (`docs/PROFILES.md`) | Stack adopters | Step-by-step for a new profile, template override rules, constitution notes, permission baseline, checklist for `doctor` to pass | `profiles/*`, README section |
| 7 | **Agent Reference** (`docs/AGENTS.md`) | Contributors | Per-agent contract: inputs (`AREA_ID`, `SCOPE`, `MODE`), required reading order, output report schema, forbidden actions | `agents/*` |
| 8 | **Artifact Reference** (`docs/ARTIFACTS.md`) | Reviewers | Annotated example of each artifact, what a good one looks like, review checklist per gate | `templates/*` |
| 9 | **Testing and Traceability** (`docs/TESTING.md`) | QA, leads | TC-ID scheme, coverage matrix, tests-first rule, how quality-engineer verifies | `test-design-template`, `quality-engineer` |
| 10 | **Troubleshooting and FAQ** | Everyone | `doctor` failure messages, Windows/WSL script mix, hook exit codes, stuck loops | Collected from real runs |
| 11 | **Contributing and Release** | Maintainers | Versioning, CHANGELOG and MIGRATION policy, bump checklist, `[ADD]/[IMP]/[DOCS]` commit tags | `CHANGELOG.md`, `CLAUDE.md` |
| 12 | **Concepts: SDD vs AIDLC** (optional split of this file) | Decision makers | Why SDD, positioning against vibe coding, Operations-phase roadmap | This file |

## Recommended sequence

1. **Run the plugin end to end once** in a scratch repo. Until then every doc describes untested behaviour,
   so this unblocks the accuracy of items 1, 3 and 10.
2. Write **1 Getting Started** and **4 Configuration Reference** (highest adoption payoff).
3. Write **2 Architecture** with diagrams (Mermaid renders on GitHub), then **3 Guide**.
4. Write **5, 6, 7** for people extending the plugin.
5. Add **8, 9** once real feature artifacts exist to use as annotated examples.

## Practices to keep docs honest

- Generate reference docs (config fields, agent inputs) from source where possible; add a `doctor` or CI
  check that fails when a documented field no longer exists.
- Link to the SKILL.md or agent file rather than copying its rules; the SKILL.md files are the contract.
- Date-stamp or version-stamp each doc (`Applies to jy-sdd 0.2.x`) and update with each version bump.
