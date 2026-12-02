# Getting Started with jy-sdd

Applies to jy-sdd 0.2.x. The plugin has not yet been run end to end (see README "Status"), so expect rough
edges and report them. Concepts are in [OVERVIEW.md](OVERVIEW.md).

## Prerequisites

- Claude Code with plugin support
- Git, and a repo to work in (new or existing)
- Node.js (the hooks are `.mjs` scripts)
- [GitHub Spec-Kit](https://github.com/github/spec-kit) CLI (`specify`). `/jy-sdd:init` can run it for you.
  Use a tagged release, not a `.dev` build.

## 1. Install the plugin

```
/plugin marketplace add jayjirakrit/jy-spec-kit
/plugin install jy-sdd@jy-spec-kit
```

To make the whole team prompted on clone, commit `extraKnownMarketplaces` and `enabledPlugins` in the repo's
`.claude/settings.json`.

## 2. Initialise the repo

```
/jy-sdd:init                  # asks for a backend and a frontend profile
/jy-sdd:init backend/fastapi frontend/react
/jy-sdd:init blank            # you describe the areas
```

`init` is safe to re-run. It will:

| Step | Result | Owner after init |
|---|---|---|
| Spec-Kit | `.specify/` via `specify init --here --integration claude` (asks first; `--script ps` on Windows, `sh` elsewhere) | Spec-Kit |
| Config | `.sdd.config.json` listing your areas | Repo |
| Knowledge | `.specify/knowledge/<area>.md` per area | Repo (edit freely) |
| Templates | `.specify/templates/*` and `overrides/spec-template.md` | Scaffold (doctor reports drift) |
| Permissions | merged into `.claude/settings.json` | Repo |
| Gitignore | ignores only per-developer state | Repo |

It never overwrites repo-owned files without asking, and never commits or pushes.

**Then write the constitution.** `init` does not. If `.specify/memory/constitution.md` has no Technology
Standards subsection per area, run `/speckit-constitution`. `init` prints each profile's `constitutionNotes`
telling you what to include: path, stack and versions, layering, reference code, quality gates, verification.
Engineers stop and report if this is missing, so do not skip it.

## 3. Check the setup

```
/jy-sdd:doctor
```

It prints `check → PASS / WARN / FAIL → fix` and changes nothing. Fix every FAIL before continuing.

## 4. Run your first feature

Start small: one user story, one area.

### 4.1 Elaboration

```
/jy-sdd:elaboration "Users can reset their password by email"
```

| Step | What happens | You do |
|---|---|---|
| Specify, Clarify | `business-analyst` writes `spec.md`; up to 3 questions may be asked at once | Answer them |
| **GATE 1** | Spec path and a short summary | **Approve**, **Revise** or **Abort** |
| Plan | `solution-architect` writes `plan.md`, `research.md`, `data-model.md`, `contracts/`, `design.md`, `test-design.md` | Wait |
| **GATE 2** | Approach, risks, test coverage in one line | **Approve**, **Revise** or **Abort** |
| Tasks, Analyze | `tasks.md` with test tasks first; consistency report | Read any CRITICAL findings |

Only Markdown under `specs/<NNN-feature>/` is written. Nothing is committed.
If analyze reports CRITICAL findings, resolve them before running execution.

Optional: commit the spec alone as `[DOCS] add <feature-name> feature spec`, then `/compact` (a hook
restores the active feature afterwards).

### 4.2 Execution

```
/jy-sdd:execution
```

1. Tasks are routed by file path to the area's engineer; cross-area work goes to `team-lead`.
2. Test tasks run first and must fail for the right reason.
3. The implement ⇄ converge loop runs at most 3 iterations.
4. `quality-engineer` writes `specs/<NNN>/quality-report.md`; `/code-review` also runs.
5. **GATE 3**: you see the verdict, findings, deviations from `design.md` and changed files, then
   **Approve**, **Request changes** or **Abort**.
6. After approval, commits are *proposed* (split by area, using your `commitTags`). Nothing is committed
   until you confirm. The plugin never pushes.

Run `/clear` before the next feature.

## 5. Resuming

Run `/jy-sdd:elaboration` with no arguments. It reads `.specify/feature.json` and resumes at the first
missing artifact: no `plan.md` → GATE 1, no `tasks.md` → GATE 2, `tasks.md` present → analyze.

## 6. Your repo's config in brief

```jsonc
{
  "profile": "custom",
  "frameworkVersion": "0.4.2",
  "requireContracts": true,
  "commitTags": ["ADD", "IMP", "DOCS"],
  "protected": [{ "glob": "backend/data/*.xlsx", "reason": "Deployed template, edit by hand." }],
  "areas": [
    { "id": "backend", "root": "backend/", "role": "backend", "tag": "BE", "gates": ["pytest"] }
  ]
}
```

- `role` selects the engineer: `backend` → `backend-engineer`, `frontend` → `frontend-engineer`, anything
  else → `team-lead`.
- `protected` globs block edits via a hook; the hook tells Claude to ask you to edit by hand.
- `lint` on an area runs after each edit and sends remaining errors back to Claude.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Skill says run `/jy-sdd:init` | `.specify/` or `.sdd.config.json` missing | Run init |
| Engineer stops, "Technology Standards missing" | Constitution lacks an area subsection | `/speckit-constitution` |
| Hooks do nothing | No `.sdd.config.json` (hooks stay silent by design) | Run init |
| Edit blocked with "protected by .sdd.config.json" | Path matches a `protected` glob | Edit by hand or change the glob |
| Lint runs nothing | Area `lint.requires` file missing (deps not installed) | Install dependencies |
| `doctor`: `.dev` Spec-Kit | Dev build installed | Reinstall a tagged release |
| Execution refuses to start | No `tasks.md` / `plan.md` | Run elaboration first |
