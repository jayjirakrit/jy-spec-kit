---
name: doctor
description: Read-only health check of a repo's SDD setup: Spec-Kit present and release-pinned, .sdd.config.json valid, area roots real, constitution has per-area Technology Standards, templates in sync with the plugin's profile, git hygiene OK. Reports problems with the exact fix; changes nothing.
user-invocable: true
---

Run these checks and print a table `check → PASS / WARN / FAIL → fix`. Change nothing.

1. **Spec-Kit**: `.specify/` exists; `.specify/init-options.json` has `integration: claude`;
   `speckit_version` is not a `.dev` build (WARN if it is). Stock skills `speckit-specify`,
   `-clarify`, `-plan`, `-tasks`, `-analyze`, `-implement`, `-converge` exist in `.claude/skills/`.
2. **Config**: `.sdd.config.json` parses; every area has `id`, `root`, `tag`; ids are unique; every
   `root` exists on disk; two areas share a `root` only if at most one lacks `include` (FAIL otherwise:
   files could not be routed); `lint.command` (if present) has `{file}` or is intentionally fileless.
   `frameworkVersion` major matches the installed plugin's major (WARN on minor/patch drift,
   FAIL on major drift, pointing at the plugin's `docs/MIGRATION.md`).
3. **Constitution**: `.specify/memory/constitution.md` has a Technology Standards section with a
   subsection for every area id.
4. **Knowledge**: every area with a `knowledge` entry has that file on disk (FAIL if missing: engineers
   would run without framework guidance; fix with `/jy-sdd:init`). If the area's `profile` still exists
   under `${CLAUDE_PLUGIN_ROOT}/profiles/`, report byte-difference from its `knowledge.md` as drift
   (INFO only: teams are expected to edit these). Areas without `knowledge` are fine (INFO).
5. **Templates**: each file listed in the area profiles' `templates`, plus each plugin default in
   `${CLAUDE_PLUGIN_ROOT}/templates/` no profile overrides, exists in
   `.specify/templates/` (FAIL if `design-template.md` or `test-design-template.md` is missing, or
   `contracts-template.md` when `requireContracts`);
   report byte-different ones as drift (WARN, show `diff` stat), not an error.
   `.specify/templates/overrides/spec-template.md` exists (WARN if missing: specs fall back to
   Spec-Kit's stock layout; fix with `/jy-sdd:init`); drift against the plugin/profile copy is a WARN.
6. **Permissions**: the `permissions.allow` entries of each area's profile are present in `.claude/settings.json`.
7. **Git hygiene**: `.gitignore` does not blanket-ignore `.claude` or `.specify`; `.claude/` and
   `.specify/` content is tracked (`git ls-files`); `.specify/feature.json` is ignored.
8. **Portability**: WARN if `.specify/init-options.json` has `script: ps` and the team uses
   macOS/Linux (ask), or if any registry `source` in `.specify/workflows/workflow-registry.json`
   is an absolute machine path.
9. **Stack words in core** (only when run inside the plugin repo itself): grep
   `plugins/jy-sdd/{agents,skills,hooks,templates}` for `fastapi|angular|react|django|backend/|frontend/|\.venv`
   and FAIL on any hit, except `skills/init` and `skills/doctor` naming profile paths such as
   `backend/fastapi` (profile folder names, not stack assumptions). Framework knowledge belongs only in
   `profiles/*/*/knowledge.md`.
