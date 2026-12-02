# CLAUDE.md

## Git

- Do not add `Co-Authored-By: Claude ...` (or any Claude/AI attribution) trailers to commit messages.
- Do not add "Generated with Claude Code" lines to PR descriptions.
- Commit subjects use tags: `[ADD]`, `[IMP]`, `[DOCS]`. A commit that bumps the version ends its
  subject with `, bump to X.Y.Z`.

## Versioning

- A version bump touches all of: `plugins/jy-sdd/.claude-plugin/plugin.json` `version`, `README.md`
  (`"frameworkVersion"` in the config example and the `## Status: vX.Y.Z` heading), and a
  `## X.Y.Z` section at the top of `CHANGELOG.md`.
- Changes not yet released go under `## Unreleased` in `CHANGELOG.md`; on a bump, fold that section
  into the new version's section instead of leaving both.
- One bump per release: if the working tree already carries an unreleased bump, add to it rather than
  bumping again.

## Profiles (`plugins/jy-sdd/profiles/<backend|frontend>/<framework>/`)

- `knowledge.md` names the targeted versions in its title, e.g. `(Odoo 19.0)`, `(Angular 22)`,
  `(Pydantic v2, SQLAlchemy 2.0, Python 3.11+)`, and its intro says how to confirm the repo's real
  version and what to do if it differs. Keep `profile.json` `description` consistent with it.
- Knowledge files are shared across repos: keep project-specific names (Serichai modules, local
  paths) out of them; record general lessons only.
- When adopting external best practices, drop dated or wrong examples (hard-coded secrets, deprecated
  APIs) rather than copying them, and add a `CHANGELOG.md` line naming the profile and source.
