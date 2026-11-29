---
name: doctor
description: Use when checking a repo's jy-sdd setup after /jy-sdd:init, after an upgrade, or when an SDD skill or hook misbehaves.
---

# SDD Doctor

Check that this repo is wired correctly to the jy-sdd plugin and report how to fix anything that
is not. The setup itself is done by `/jy-sdd:init`.

- **Covers**: Spec-Kit install and release pin, `.sdd.config.json` validity, area roots,
  constitution Technology Standards, knowledge files, templates and permissions against the plugin
  profiles, git hygiene and portability.
- **Output**: one PASS / WARN / FAIL table with the fix for each problem. Changes nothing.
- **When**: after `/jy-sdd:init`, after upgrading the plugin or Spec-Kit, or when an SDD skill or
  hook misbehaves.

## Rules

- **Read-only.** Never create, edit, move or delete a file, and never run an install or git command
  that changes state.
- Run every check, even after a FAIL, so the user gets the full picture in one pass.
- Severity: **FAIL** = an SDD skill or hook will break; **WARN** = works but is risky or drifting;
  **INFO** = expected difference, no action needed.

## Checks

1. **Spec-Kit**
   - `.specify/` exists; `.specify/init-options.json` has `integration: claude`.
   - `speckit_version` is not a `.dev` build (WARN if it is).
   - Stock skills `speckit-specify`, `-clarify`, `-plan`, `-tasks`, `-analyze`, `-implement` and
     `-converge` exist in `.claude/skills/`.
2. **Config** (`.sdd.config.json`)
   - Parses; every area has `id`, `root` and `tag`; ids are unique; every `root` exists on disk.
   - Two areas share a `root` only if at most one lacks `include` (FAIL otherwise: files could not
     be routed).
   - `lint.command` (if present) contains `{file}` or is intentionally fileless.
   - `frameworkVersion` major matches the installed plugin's major (WARN on minor/patch drift, FAIL
     on major drift, pointing at the plugin's `docs/MIGRATION.md`).
3. **Constitution**: `.specify/memory/constitution.md` has a Technology Standards section with a
   subsection for every area id.
4. **Knowledge**
   - Every area with a `knowledge` entry has that file on disk (FAIL if missing: engineers would run
     without framework guidance; fix with `/jy-sdd:init`).
   - If the area's `profile` still exists under `${CLAUDE_PLUGIN_ROOT}/profiles/`, report a
     byte-difference from its `knowledge.md` as drift (INFO: teams are expected to edit these).
   - Areas without `knowledge` are fine (INFO).
5. **Templates**
   - Each file listed in the area profiles' `templates`, plus each plugin default in
     `${CLAUDE_PLUGIN_ROOT}/templates/` that no profile overrides, exists in `.specify/templates/`.
     FAIL if `design-template.md` or `test-design-template.md` is missing, or
     `contracts-template.md` when `requireContracts`.
   - Byte-different templates are drift (WARN, show the `diff` stat), not an error.
   - `.specify/templates/overrides/spec-template.md` exists (WARN if missing: specs fall back to
     Spec-Kit's stock layout; fix with `/jy-sdd:init`); drift against the plugin/profile copy is a WARN.
6. **Permissions**: the `permissions.allow` entries of each area's profile are present in
   `.claude/settings.json`.
7. **Git hygiene**
   - `.gitignore` does not blanket-ignore `.claude` or `.specify`.
   - `.claude/` and `.specify/` content is tracked (`git ls-files`).
   - `.specify/feature.json` is ignored.
8. **Portability**: WARN if `.specify/init-options.json` has `script: ps` and the team uses
   macOS/Linux (ask), or if any registry `source` in `.specify/workflows/workflow-registry.json` is
   an absolute machine path.
9. **Stack words in core** (only when run inside the plugin repo itself): grep
   `plugins/jy-sdd/{agents,skills,hooks,templates}` for
   `fastapi|angular|react|django|backend/|frontend/|\.venv` and FAIL on any hit, except
   `skills/init` and `skills/doctor` naming profile paths such as `backend/fastapi` (profile folder
   names, not stack assumptions). Framework knowledge belongs only in `profiles/*/*/knowledge.md`.

## Completion Report

Print one table, one row per check:

| Check | Result | Detail / Fix |
|-------|--------|--------------|
| 1. Spec-Kit | PASS | |
| 2. Config | FAIL | `web` root `apps/web` missing → fix `root` or create the folder |

Then one line with the FAIL / WARN counts and the single most important next action
(usually `/jy-sdd:init` for a FAIL, nothing for all PASS).

## Done When

- [ ] All 9 checks ran (check 9 only inside the plugin repo) and appear in the table
- [ ] Every FAIL and WARN names the exact fix
- [ ] No file was changed
