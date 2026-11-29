# jy-sdd Architecture

Applies to jy-sdd 0.2.x. Concepts: [OVERVIEW.md](OVERVIEW.md). Usage: [GETTING-STARTED.md](GETTING-STARTED.md).

## 1. Repository layout

```
jy-spec-kit/
├── .claude-plugin/marketplace.json      # marketplace listing
├── docs/                                # this documentation
└── plugins/jy-sdd/
    ├── .claude-plugin/plugin.json       # name, version
    ├── skills/{init,elaboration,execution,doctor}/SKILL.md
    ├── agents/                          # 6 role prompts
    ├── hooks/{hooks.json,*.mjs}         # guard, lint, compact restore
    ├── templates/                       # spec, design, test-design, contracts
    └── profiles/
        ├── backend/fastapi/             # kind: area  (profile.json + knowledge.md)
        ├── frontend/{angular,react}/    # kind: area
        └── blank/                       # kind: blank
```

## 2. Layers and ownership

```
┌──────────────────────────────────────────────────────────────┐
│ Repo      .sdd.config.json · constitution · knowledge · specs │  repo-owned
├──────────────────────────────────────────────────────────────┤
│ Profile   area gates/lint/permissions · knowledge · templates │  copied by init
├──────────────────────────────────────────────────────────────┤
│ Core      skills · agents · hooks (no stack words)            │  plugin-owned
├──────────────────────────────────────────────────────────────┤
│ Spec-Kit  stock speckit-* skills, scripts, templates (pinned) │  third party
└──────────────────────────────────────────────────────────────┘
```

Rules: lower layers never name a stack; stack facts reach core only through the repo's config, the
constitution and area `knowledge` files. `/jy-sdd:doctor` greps core for stack words to enforce this.

| Asset | Source | Installed to | Updated by |
|---|---|---|---|
| Skills, agents, hooks | plugin | loaded from plugin (`${CLAUDE_PLUGIN_ROOT}`) | plugin upgrade |
| `.sdd.config.json` | built by init | repo root | team |
| Area `knowledge.md` | profile | `.specify/knowledge/<id>.md` | team |
| Templates | plugin and profiles | `.specify/templates/` | team (drift reported) |
| Spec template | plugin or profile | `.specify/templates/overrides/spec-template.md` | team |
| Permissions | profiles | `.claude/settings.json` | team |

Spec-Kit resolves `overrides/` before its core templates, so the stock file is untouched and a Spec-Kit
upgrade cannot clobber the override.

## 3. Configuration resolution

`hooks/config.mjs` is the single reader of `.sdd.config.json`.

- `loadConfig(root)` returns `null` if the file is missing or invalid, so hooks stay silent in repos not
  set up with `init`.
- `areaOf(cfg, rel)` picks the area whose `root` is a prefix of the edited path.
- `matchesAny` / `globToRegExp` implement a minimal glob: `**`, `*`, `?`, `{a,b}`. Matching is
  case-insensitive; edited paths are normalised to forward slashes relative to the project root, and paths
  outside the project are ignored.

Area fields: `id`, `root`, `role`, `tag`, `gates[]`, optional `knowledge`, `profile`, `verify`,
`protected[]`, `lint{match,cwd,requires,command[]}`. Top level: `profile`, `frameworkVersion`,
`requireContracts`, `commitTags[]`, `protected[]`.

## 4. Orchestration

Skills run in the main thread and call two kinds of things: stock Spec-Kit skills (via `Skill`) and plugin
agents (via `Agent`). The orchestrator adds instructions to the stock skill call (for example, "dispatch
`solution-architect` for Phases 0 and 1") rather than modifying the stock skill.

### 4.1 Elaboration

```mermaid
sequenceDiagram
    actor H as Human
    participant E as elaboration (main thread)
    participant S as speckit-* skills
    participant BA as business-analyst
    participant SA as solution-architect
    E->>S: specify (+ "delegate spec to BA")
    S->>BA: SPEC_FILE, template, description
    BA-->>S: spec.md (+ OPEN QUESTIONS)
    E->>H: ask OPEN QUESTIONS (max 3)
    E->>S: clarify
    E->>H: GATE 1 (Approve / Revise / Abort)
    E->>S: plan (+ "delegate Phases 0-1 to SA")
    S->>SA: FEATURE_SPEC, IMPL_PLAN, SPECS_DIR
    SA-->>S: plan, research, data-model, contracts, design, test-design
    E->>H: GATE 2
    E->>S: tasks (tests first, aligned to design.md)
    E->>S: analyze (CRITICAL if P1 scenario has no TC)
```

Artifact dependency:

```
spec.md → plan.md ─┬→ research.md
                   ├→ data-model.md
                   ├→ contracts/*.md
                   ├→ design.md
                   └→ test-design.md ─┐
                        design.md ────┴→ tasks.md → analyze
```

### 4.2 Execution

```mermaid
sequenceDiagram
    actor H as Human
    participant X as execution (main thread)
    participant ENG as backend / frontend engineer
    participant TL as team-lead
    participant QE as quality-engineer
    loop up to 3 iterations
        X->>ENG: task + AREA_ID (single area)
        X->>TL: task (cross-area / outside areas)
        ENG-->>X: report block
        X->>X: tick tasks.md, then speckit-converge
    end
    par per area lane
        X->>QE: SCOPE=<area>, MODE=fresh
    end
    X->>QE: SCOPE=integration
    QE-->>X: quality-report.md
    X->>X: /code-review on diff since start HEAD
    X->>H: GATE 3
    X->>H: propose commits (confirm required)
```

**Routing**: for each task, take the target file paths and find the area by `root`.
- All in one area → engineer for that area's `role`.
- Spanning areas, outside every area, or a role that is neither backend nor frontend → `team-lead`.
- `[P]` tasks without dependencies may run concurrently, including across areas.

**State** lives on disk, not in the conversation: `tasks.md` checkboxes, `quality-report.md`, `feature.json`.
Only the main thread edits `tasks.md`; subagents report and do not tick boxes.

**Failure policy**: a failed sequential task, a declined checklist gate, or a persistent FAIL verdict ends
the loop and goes to a human. Each lane gets one fix pass and one delta re-review.

### 4.3 Agent contract

| Aspect | Rule |
|---|---|
| Input | `AREA_ID` (engineers), `FEATURE_DIR`, task list with TC-IDs; quality-engineer also `SCOPE`, `MODE` |
| Read order | `.sdd.config.json` → constitution (Technology Standards) → area `knowledge` → `CLAUDE.md` → plan/contracts/design |
| Precedence | Constitution and reference code beat `knowledge`; contracts beat engineer judgment |
| Output | Fixed block: `STATUS`, `COMPLETED`, `FAILED`, `FILES CHANGED`, `VERIFICATION`, `ASSUMPTIONS / DEVIATIONS`, `OPEN QUESTIONS` |
| Missing inputs | Stop and report; never guess a stack |
| Restrictions | No edits to `protected` paths; quality-engineer has `Edit` and `NotebookEdit` disallowed |

## 5. Hooks

All three read the hook JSON from stdin (`_lib.mjs`) and need Node. Commands use `${CLAUDE_PLUGIN_ROOT}`.

| Hook | Event / matcher | Timeout | Behaviour | Exit |
|---|---|---|---|---|
| `guard-protected.mjs` | PreToolUse `Edit\|Write\|NotebookEdit` | 10s | Compare edited path with top-level and per-area `protected` globs | 2 blocks the edit and prints reason |
| `lint-area.mjs` | PostToolUse `Edit\|Write` | 60s | Find the area, check `lint.match` (relative to area root) and `lint.requires`, run `lint.command` with `{file}` replaced; `node` resolves to the running Node binary, avoiding `npx` | 2 returns remaining errors to Claude |
| `compact-context.mjs` | SessionStart `compact` | 10s | Print the active feature directory from `.specify/feature.json` and a reminder to re-read artifacts and run `git status` | 0, stdout becomes context |

Design choices: hooks fail open (no config, no match, missing deps → exit 0) so they never block a repo that
isn't initialised; only a real rule violation or a real lint error produces exit 2.

## 6. Profiles

| `kind` | Contains | Used by init |
|---|---|---|
| `area` | `area` object (id, root, role, tag, gates, lint, verify), `permissions.allow`, `knowledge`, `constitutionNotes`, optional `templates` | One area in config |
| `blank` | Empty `config` | Interactive area entry |

Init assembles the config from the chosen profiles, copies `knowledge.md`, templates and unions the
permission lists into `.claude/settings.json`. Several area profiles of the same role are allowed when each
gets a distinct `id` and `root`.

## 7. Versioning

- Plugin version: `plugins/jy-sdd/.claude-plugin/plugin.json`, copied into `.sdd.config.json` as
  `frameworkVersion` at init.
- `doctor` compares majors: minor/patch drift is WARN, major drift is FAIL and points at
  [MIGRATION.md](MIGRATION.md).
- Spec-Kit is pinned to a release; `.dev` builds are a WARN.

## 8. Extension points

| To add | Do |
|---|---|
| A stack | New `profiles/<role>/<framework>/profile.json` + `knowledge.md`; no core change |
| An area to a repo | Edit `.sdd.config.json` `areas` |
| A role | Not supported beyond backend/frontend; other roles fall back to `team-lead` |
| A protected path | Add a glob (optionally with `reason`) to `protected` |

## 9. Open questions

- Hook and skill loading, and `${CLAUDE_PLUGIN_ROOT}` expansion, are unverified in a live install.
- `lint-area` only matches an area by path prefix, so nested areas resolve to the first declared match.
- Windows: Spec-Kit scripts are `ps` or `sh`, picked per `init-options.json`; mixed-OS teams need a decision.
