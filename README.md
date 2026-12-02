# jy-spec-kit

A Claude Code plugin marketplace that layers a team **spec-driven development (SDD)** workflow on top of
[GitHub Spec-Kit](https://github.com/github/spec-kit). It is a thin wrapper: Spec-Kit stays stock and
pinned, this plugin adds the orchestration, agents, hooks and per-stack profiles.

## What you get (plugin `jy-sdd`)

| Piece | Where | Purpose |
|---|---|---|
| `/jy-sdd:init` | `skills/init` | Wire a repo: Spec-Kit, profile, `.sdd.config.json`, templates, permissions |
| `/jy-sdd:intent` | `skills/intent` | Grill a rough idea into a confirmed `intent.md` brief (business language only) before the spec is written |
| `/jy-sdd:elaboration` | `skills/elaboration` | specify → clarify → **gate** → plan (+`design.md`, `test-design.md`) → **gate** → tasks (tests first) → analyze |
| `/jy-sdd:execution` | `skills/execution` | implement ⇄ converge → quality review ∥ `/code-review` → **gate** → optional commit |
| `/jy-sdd:doctor` | `skills/doctor` | Read-only setup health check |
| Agents | `agents/` | `business-analyst`, `solution-architect`, `team-lead`, `backend-engineer`, `frontend-engineer`, `quality-engineer` |
| Hooks | `hooks/` | config-driven path guard, per-area lint-on-edit, post-compact context restore |
| Templates | `templates/` | Stack-neutral defaults: `spec-template.md` (installed as a Spec-Kit override), `design-template.md`, `test-design-template.md` (a profile may override any of them) |
| Profiles | `profiles/` | Per-area `backend/fastapi`, `frontend/angular`, `frontend/react`, `backend/odoo` + `frontend/odoo-owl` (gates, lint, permissions, `knowledge.md`); `blank` |

## Install

```
/plugin marketplace add jayjirakrit/jy-spec-kit
/plugin install jy-sdd@jy-spec-kit
```

Then, in the target repo: `/jy-sdd:init` → `/jy-sdd:doctor` → `/jy-sdd:intent "<idea>"` → `/jy-sdd:elaboration "<feature>"` → `/jy-sdd:execution`.

To pin the plugin for the whole team, commit it in the repo's `.claude/settings.json`
(`extraKnownMarketplaces` + `enabledPlugins`) so cloning prompts the install.

## How it stays stack-agnostic

Three layers, strictly separated:

1. **Core** (`agents/`, `skills/`, `hooks/`): no stack words. `/jy-sdd:doctor` greps for them.
2. **Profiles** (`profiles/<role>/<framework>/`): one per area: gates, lint, permissions and a
   `knowledge.md` of framework idioms. Pick a backend and a frontend independently.
3. **Repo config** (`.sdd.config.json`, repo-owned): any number of `areas`; each may point at its
   own copy of the knowledge file (`.specify/knowledge/<area id>.md`), which the team can edit.

```jsonc
{
  "profile": "custom",
  "frameworkVersion": "0.4.1",
  "requireContracts": true,
  "commitTags": ["ADD", "IMP", "DOCS"],
  "protected": [{ "glob": "backend/data/*.xlsx", "reason": "Deployed template, edit by hand." }],
  "areas": [
    { "id": "backend", "root": "backend/", "role": "backend", "tag": "BE", "gates": ["pytest"],
      "profile": "backend/fastapi", "knowledge": ".specify/knowledge/backend.md" },
    { "id": "frontend", "root": "frontend/", "role": "frontend", "tag": "FE",
      "profile": "frontend/angular", "knowledge": ".specify/knowledge/frontend.md",
      "lint": { "match": "src/**/*.{ts,html}", "requires": "node_modules/eslint/bin/eslint.js",
                "command": ["node", "node_modules/eslint/bin/eslint.js", "--fix", "{file}"] } }
  ]
}
```

Domain rules (calendars, currencies, language) belong in the repo's constitution, never in the core.

## Adding a framework profile

Create `plugins/jy-sdd/profiles/<backend|frontend>/<framework>/` with:

- `profile.json`: `kind: "area"`, `description`, `area` (id, root, role, tag, gates, optional lint/verify),
  `permissions.allow`, `knowledge: "knowledge.md"`, `constitutionNotes`, optional `templates`.
- `knowledge.md`: structure, idioms, pitfalls, testing, verification beyond unit tests, and the
  language/shape of `design.md` snippets for that framework.

Nothing else changes.

## Status: v0.4.1 (untested skeleton)

Extracted from the Serichai web portal's local setup. **Not yet run end to end.** Known gaps:

- Plugin skill/hook loading and `${CLAUDE_PLUGIN_ROOT}` expansion not yet verified in a live install.
- The `knowledge.md` files are initial drafts from general framework practice; review them against
  your real versions and conventions. The React profile assumes Vitest (`npm test -- --run`).
- Profile composition in `/jy-sdd:init` is described in the skill but not yet exercised end to end.
- Stock Spec-Kit's own scripts are PowerShell or bash depending on `specify init --script`; the plugin
  only picks the matching one. Mixed Windows + macOS/Linux teams should choose `sh` under WSL/Git Bash or
  commit both script sets.
- Versions: pin Spec-Kit to a release, not `0.16.1.dev0`.

See `CHANGELOG.md` and `docs/MIGRATION.md`.
