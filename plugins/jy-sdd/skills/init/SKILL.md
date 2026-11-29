---
name: init
description: Set up a repo for the SDD plugin. Installs Spec-Kit if missing, picks a backend and a frontend profile, writes .sdd.config.json, copies each area's framework knowledge, the templates and the permission baseline, and updates .gitignore. Safe to re-run; never overwrites repo-owned files without asking.
argument-hint: "[area profiles: backend/fastapi frontend/react | blank]"
user-invocable: true
---

## User Input

```text
$ARGUMENTS
```

## What this does

Wires one repo to this plugin. Ownership rules:
- **Plugin-owned** (never copied): agents, orchestrators, hooks. They load from the plugin.
- **Repo-owned** (never overwritten without asking): `.sdd.config.json`, `.specify/memory/constitution.md`, `CLAUDE.md`, `specs/`.
- **Scaffold** (copied once; `/jy-sdd:doctor` reports drift): templates, per-area `knowledge.md`
  files (`.specify/knowledge/`), permission baseline.

## Steps

1. **Spec-Kit.** If `.specify/` is missing, tell the user to install it with the Claude
   integration and ask permission to run `specify init --here --integration claude` (choose
   `--script sh` on macOS/Linux, `--script ps` on Windows). Do not use a dev build; note the
   installed `specify version` in the report. If `.specify/` exists, continue.
2. **Profiles.** Profiles are composable, one per area. Layout under `${CLAUDE_PLUGIN_ROOT}/profiles/`:
   - `backend/<framework>/` and `frontend/<framework>/` (`kind: "area"`): one area each, with its
     gates, lint, permissions and a `knowledge.md`.
   - `blank` (`kind: "blank"`): no areas, asked interactively.

   If `$ARGUMENTS` names `role/framework` paths, use them. Otherwise `AskUserQuestion`
   in turn: a backend profile (or none), a frontend profile (or none), listing each profile's
   `description`; offer `blank` / custom areas as an alternative. A repo may pick several area
   profiles of the same role (e.g. two frontends): ask for a distinct `id` and `root` for each.
3. **Config.** Build the area list: for each chosen area profile take its `area` object, set
   `"profile"` to its path (e.g. `backend/fastapi`) and `"knowledge"` to
   `.specify/knowledge/<area id>.md`; let the user override `id`, `root` and `tag`. Copy `include`
   as is (areas sharing a root, e.g. a framework whose backend and frontend live in one module tree).
   Ask the user to replace any `<placeholder>` left in gate or lint commands (e.g. `<module>`, `<db>`). Take
   top-level fields from defaults: `commitTags` `["ADD","IMP","DOCS"]`, `protected` `[]`, and
   `requireContracts` `true` when there is more than one area, else `false`.
   If `.sdd.config.json` exists, show a diff against the result and ask before changing anything.
   Otherwise write it, with `"profile"` = `"custom"` and `"frameworkVersion"` =
   the plugin version from `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`.
   - `blank` (or no area profile chosen): ask the user for each area's `id`, `root`,
     `role` (`backend` or `frontend`; it selects the engineer agent, anything else falls back to `team-lead`), `tag` and gate commands; optionally a `lint` entry (see
     `hooks/lint-area.mjs` header) and `protected` globs. These areas have no `knowledge` entry.
   - Verify every area `root` exists on disk; warn if not.
4. **Knowledge.** For each area with a `knowledge` entry, copy the profile's `knowledge.md` to that
   path (ask before overwriting). These are repo-owned after the copy: the team edits them to record
   its conventions, and `/jy-sdd:doctor` reports drift without treating it as an error.
5. **Templates.** For each path in each chosen profile's `templates` (optional), copy it from the
   profile folder into `.specify/templates/` (ask before overwriting). Then, for each plugin default in
   `${CLAUDE_PLUGIN_ROOT}/templates/` (`design-template.md`, `test-design-template.md`, and
   `contracts-template.md` when `requireContracts`; not
   `spec-template.md`, handled below) whose
   file name no profile supplies, copy the default the same way. Then, if
   `.specify/templates/plan-template.md` lacks them, append the "API Contracts" (when
   `requireContracts`), "Design Sketches" and "Test Design" sections that point at
   `contracts/`, `design.md` and `test-design.md`.
   Finally, copy the spec template (the profile's `templates/spec-template.md` if it supplies one,
   else `${CLAUDE_PLUGIN_ROOT}/templates/spec-template.md`) to
   `.specify/templates/overrides/spec-template.md` (ask before overwriting). Spec-Kit resolves
   `overrides/` ahead of its core `spec-template.md`, so the core file stays stock and a Spec-Kit
   upgrade can't clobber the override.
6. **Permissions.** Merge the union of the chosen profiles' `permissions.allow` into the repo's committed
   `.claude/settings.json` (create if needed; preserve existing entries; keep the repo's own
   `deny` rules). Plugins cannot ship permission settings, so this is the only way they reach teammates.
7. **Constitution.** If `.specify/memory/constitution.md` has no "Technology Standards" section
   with a subsection per area id, tell the user to run `/speckit-constitution` and give them each
   chosen profile's `constitutionNotes`, labelled by area id. Do not write it yourself.
8. **Git hygiene.** Make sure `.gitignore` ignores only per-developer state:
   `.claude/settings.local.json`, `.specify/feature.json`, `.specify/.workflow-install.lock`.
   Remove any blanket `.claude` / `.specify` ignore (ask first).
9. **Report** what was written, what was skipped, and next steps: commit the setup
   (`[IMP][DOC]`-style per the repo's conventions), run `/jy-sdd:doctor`, then `/jy-sdd:elaboration`.

Never commit or push on the user's behalf.
