---
name: init
description: Use when adopting the jy-sdd plugin in a repo, changing its areas, or fixing setup that /jy-sdd:doctor reports missing.
argument-hint: "[area profiles, e.g. backend/fastapi frontend/react | blank]"
---

# SDD Init

Wire one repo to this plugin so `/jy-sdd:elaboration` and `/jy-sdd:execution` can run. Health
checks afterwards are `/jy-sdd:doctor`.

- **Does**: installs Spec-Kit if missing, picks one profile per area (backend, frontend or blank),
  writes `.sdd.config.json`, copies each area's knowledge file, the templates and the permission
  baseline, and fixes `.gitignore`.
- **When**: adopting the plugin in a repo, adding or changing areas, or when `/jy-sdd:doctor`
  reports missing setup.
- **Safe to re-run**: asks before overwriting any repo-owned file and never commits.

## User Input

```text
$ARGUMENTS
```

Consider the user input before proceeding (if not empty).

## Ownership Rules

| Kind | Files | Rule |
|------|-------|------|
| **Plugin-owned** | agents, orchestrator skills, hooks | Never copied; they load from the plugin. |
| **Repo-owned** | `.sdd.config.json`, `.specify/memory/constitution.md`, `CLAUDE.md`, `specs/` | Never overwritten without asking. |
| **Scaffold** | templates, per-area `knowledge.md` (`.specify/knowledge/`), permission baseline | Copied once; `/jy-sdd:doctor` reports drift. |

Never commit or push on the user's behalf.

## Workflow

### Step 1 — Spec-Kit

If `.specify/` is missing, tell the user to install it with the Claude integration and ask
permission to run `specify init --here --integration claude` (`--script sh` on macOS/Linux,
`--script ps` on Windows). Do not use a dev build; note the installed `specify version` in the
report. If `.specify/` exists, continue.

### Step 2 — Profiles

Profiles are composable, one per area. Layout under `${CLAUDE_PLUGIN_ROOT}/profiles/`:

- `backend/<framework>/` and `frontend/<framework>/` (`kind: "area"`): one area each, with its
  gates, lint, permissions and a `knowledge.md`.
- `blank` (`kind: "blank"`): no areas; they are asked interactively.

If `$ARGUMENTS` names `role/framework` paths, use them. Otherwise `AskUserQuestion` in turn for a
backend profile (or none) and a frontend profile (or none), listing each profile's `description`;
offer `blank` / custom areas as an alternative. A repo may pick several area profiles of the same
role (e.g. two frontends): ask for a distinct `id` and `root` for each.

### Step 3 — Config

1. For each chosen area profile, take its `area` object, set `"profile"` to its path (e.g.
   `backend/fastapi`) and `"knowledge"` to `.specify/knowledge/<area id>.md`; let the user override
   `id`, `root` and `tag`.
2. Copy `include` as is (areas sharing a root, e.g. a framework whose backend and frontend live in
   one module tree).
3. Ask the user to replace any `<placeholder>` left in gate or lint commands (e.g. `<module>`, `<db>`).
4. Top-level defaults: `commitTags` `["ADD","IMP","DOCS"]`, `protected` `[]`, `requireContracts`
   `true` when there is more than one area, else `false`.
5. `blank` (or no area profile chosen): ask for each area's `id`, `root`, `role` (`backend` or
   `frontend`; it selects the engineer agent, anything else falls back to `team-lead`), `tag` and
   gate commands; optionally a `lint` entry (see the `hooks/lint-area.mjs` header) and `protected`
   globs. These areas have no `knowledge` entry.
6. If `.sdd.config.json` exists, show a diff against the result and ask before changing anything.
   Otherwise write it with `"profile": "custom"` and `"frameworkVersion"` set to the plugin version
   from `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`.
7. Verify every area `root` exists on disk; warn if not.

### Step 4 — Knowledge

For each area with a `knowledge` entry, copy the profile's `knowledge.md` to that path (ask before
overwriting). The copies are repo-owned: the team edits them to record its conventions, and
`/jy-sdd:doctor` reports drift without treating it as an error.

### Step 5 — Templates

Copy into `.specify/templates/`, asking before overwriting:

1. Each path in each chosen profile's `templates` (optional), from the profile folder.
2. Each plugin default in `${CLAUDE_PLUGIN_ROOT}/templates/` whose file name no profile supplies:
   `design-template.md`, `test-design-template.md`, and `contracts-template.md` when
   `requireContracts` (not `spec-template.md`, handled in 4).
3. If `.specify/templates/plan-template.md` lacks them, append the "API Contracts" (when
   `requireContracts`), "Design Sketches" and "Test Design" sections that point at `contracts/`,
   `design.md` and `test-design.md`.
4. The spec template (the profile's `templates/spec-template.md` if it supplies one, else
   `${CLAUDE_PLUGIN_ROOT}/templates/spec-template.md`) to
   `.specify/templates/overrides/spec-template.md`. Spec-Kit resolves `overrides/` ahead of its
   core `spec-template.md`, so the core file stays stock and a Spec-Kit upgrade can't clobber the
   override.

### Step 6 — Permissions

Merge the union of the chosen profiles' `permissions.allow` into the repo's committed
`.claude/settings.json` (create it if needed; preserve existing entries; keep the repo's own `deny`
rules). Plugins cannot ship permission settings, so this is the only way they reach teammates.

### Step 7 — Constitution

If `.specify/memory/constitution.md` has no "Technology Standards" section with a subsection per
area id, tell the user to run `/speckit-constitution` and give them each chosen profile's
`constitutionNotes`, labelled by area id. Do not write it yourself.

### Step 8 — Git Hygiene

Make sure `.gitignore` ignores only per-developer state: `.claude/settings.local.json`,
`.specify/feature.json`, `.specify/.workflow-install.lock`. Remove any blanket `.claude` /
`.specify` ignore (ask first).

## Completion Report

- What was written, what was skipped (and why), and the installed `specify version`
- Next steps: commit the setup following the repo's conventions (e.g. `[IMP] set up jy-sdd`), run
  `/jy-sdd:doctor`, then `/jy-sdd:elaboration`

## Done When

- [ ] Spec-Kit installed and `.sdd.config.json` written (or its diff approved or declined)
- [ ] Knowledge files, templates, spec override and permissions in place for every chosen profile
- [ ] Constitution gaps reported to the user, not written
- [ ] `.gitignore` ignores only per-developer state
- [ ] Nothing committed or pushed
