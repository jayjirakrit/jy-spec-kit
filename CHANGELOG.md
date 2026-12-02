# Changelog

## 0.4.2

- New `/jy-sdd:intent`: interviews the user as a design tree (rounds of numbered questions with recommended answers; repo facts found by sub-agents) and writes a confirmed, business-only `intent.md` into the feature directory, then hands off to `/jy-sdd:elaboration` or `/speckit-specify`.
- `backend/odoo` and `frontend/odoo-owl` now target **Odoo 19.0** (were 18.0). The backend knowledge
  file has a "19.0 specifics" section: `models.Constraint` / `models.Index` / `models.UniqueIndex`
  instead of `_sql_constraints`, the `Domain` API instead of `odoo.osv`, `self.env.cr/context/uid`
  instead of `record._cr/_context/_uid`, `_read_group` / `formatted_read_group` instead of
  `read_group`, `@api.private`, `type="jsonrpc"` controllers, the JSON-2 external API, demo data no
  longer loaded by default, and `res.users.group_ids`. The frontend file covers `jsonrpc` routes,
  demo data in tests and the tour step format.
- Both Odoo knowledge files gained best practices drawn from a 19.0 core source review. Backend:
  inheritance patterns, field attributes and translated-field domains, `check_access` /
  `has_access`, `@api.readonly`, request retries and `cr.postcommit` for side effects, cron
  batching, global-vs-group record rules, `ormcache` keys, reports and test helpers. Frontend: asset
  bundles, an extension ladder (`js_class` before `patch()`), `webRead`/`webSearchRead` with a
  specification, field-widget and service conventions, arch fields read by JS, and Hoot helpers.
- `frontend/angular` now targets **Angular 22** (some rules also apply from v20): strict TypeScript,
  no `standalone: true` / explicit `OnPush` where they are defaults, `input()` / `output()` /
  `model()`, `host` instead of `@HostBinding` / `@HostListener`, `linkedSignal()`, native control
  flow, class/style bindings instead of `ngClass` / `ngStyle`, no `CommonModule`,
  `NgOptimizedImage`, Signal Forms, `@Service`, and AXE / WCAG AA as a hard requirement.
- `backend/fastapi` now targets **Pydantic v2, SQLAlchemy 2.0 and Python 3.11+**, with practices from
  zhanymkanov/fastapi-best-practices: domain-package layout under `src/`, a shared base schema,
  per-domain `BaseSettings`, validation and ownership checks as chained dependencies, async vs sync
  route rules and `run_in_threadpool`, `BackgroundTasks` vs a task queue, hidden docs outside
  allowed environments, SQL-first queries, constraint naming conventions, dated Alembic migration
  names, table naming, async `httpx` tests from day one, and ruff.
- Repos already set up on 18.0 keep their own `.specify/knowledge/` copies; `/jy-sdd:doctor` reports
  the difference as drift (INFO). Re-run `/jy-sdd:init` only after upgrading to 19.0.

## 0.4.1

- Skill descriptions are now one line starting "Use when …"; the detail they held moved to the top of
  each skill body. Descriptions no longer contain characters that strict YAML readers reject.
- All four skills share one layout (purpose, input, rules/preconditions, numbered steps, completion
  report, Done When checklist). `/jy-sdd:elaboration` steps are numbered 0-8; `/jy-sdd:execution`'s
  review gate is named GATE 3, matching the docs.
- `/jy-sdd:execution`: area routing, dependency and report-block rules moved from the engineer
  Testing Rules into the coordinator's Dispatch Rules.
- `/jy-sdd:init` suggests `[IMP]` for the setup commit (was `[IMP][DOC]`, not a configured tag).
- Spec: `specs/001-standardize-skill-metadata/spec.md`.

## 0.4.0

- New profiles, targeting Odoo 18.0, `backend/odoo` (Odoo server framework: ORM, security, views, controllers, tests) and
  `frontend/odoo-owl` (OWL components, services, registries, QWeb, asset bundles, tours), each with a
  `knowledge.md`. They share the `addons/` tree, so gates carry `<db>` / `<module>` placeholders that
  `/jy-sdd:init` asks the user to fill in.
- Areas may now share a `root`: optional `include` globs (relative to `root`) route files to an area, and
  the area without `include` takes the rest. `hooks/config.mjs` `areaOf`, `/jy-sdd:execution` routing and
  `/jy-sdd:doctor` honour it. Existing configs are unaffected.

## 0.3.0

- Profiles are now per area and composable: `profiles/backend/fastapi`, `profiles/frontend/angular`,
  `profiles/frontend/react`. `/jy-sdd:init` asks for a backend and a frontend profile separately, so
  FastAPI pairs with Angular or React (or either alone, or several areas of one role).
- The monolithic `fastapi-angular` profile is removed; pick `backend/fastapi` + `frontend/angular` instead. `blank` is unchanged in use.
- Each area profile ships a `knowledge.md` (framework idioms, pitfalls, testing, verification, design
  snippet style). `/jy-sdd:init` copies it to `.specify/knowledge/<area id>.md` and records the path in
  the area's new optional `knowledge` field; engineers, `solution-architect` and `team-lead` read it.
  The repo owns the copy and can edit it.
- `templates/contracts-template.md` is now a stack-neutral plugin default (was `fastapi-angular` only);
  that profile's own design template is dropped in favour of the plugin default.
- `/jy-sdd:doctor` checks that each area's knowledge file exists; the stack-word check also covers `templates/`.
- Existing `.sdd.config.json` files keep working unchanged.

## 0.2.1

- New plugin-level `templates/spec-template.md`, a more readable spec layout: metadata table,
  business context (current state / problem / desired outcome), before/after value, in/out scope,
  "As a … I want … so that …" user stories with Given/When/Then tables, edge-case, requirement,
  NFR, entity and success-criteria tables, plus optional constraints, dependencies, risks and
  stakeholders. IDs (`US<n>.AS<m>`, `EC-<n>`, `FR-###`, `SC-###`) are unchanged; `NFR-###` is new.
- `/jy-sdd:init` installs it at `.specify/templates/overrides/spec-template.md` (Spec-Kit resolves
  overrides before core); `/jy-sdd:doctor` warns when it is missing.
- `business-analyst` fills the spec in the new section order and drops unused optional sections.

## 0.2.0

- New `test-design.md` artifact written by the solution-architect during plan: test strategy and
  layers per area, coverage matrix, Given/When/Then test cases (TC-IDs), one reference test per layer.
- Plugin-level default templates `templates/design-template.md` and `templates/test-design-template.md`;
  `/jy-sdd:init` copies them when the profile doesn't supply its own, `/jy-sdd:doctor` checks them.
- Elaboration: GATE 2 reviews test coverage; tasks are tests-first; analyze flags a P1 scenario
  without a TC, or a TC without a test task, as CRITICAL.
- Execution: testing rules passed to every engineer dispatch; quality review traces TCs to tests.
- `design.md` lists TC-IDs per key file instead of "Specs must assert" bullets.

## 0.1.0 (plugin id: `jy-sdd`)

- Initial extraction from the Serichai web portal setup.
- Orchestrators `/jy-sdd:elaboration` and `/jy-sdd:execution` now carry the delegation logic that was
  previously patched into stock `speckit-specify`, `-plan`, `-tasks` and `-implement`, so stock
  Spec-Kit skills stay unmodified.
- `area-engineer` replaced by role-specific `backend-engineer` and `frontend-engineer` (routed by
  the area's `role`), plus a new `team-lead` for cross-area tasks and engineer open questions.
- Hooks read `.sdd.config.json` (`guard-protected`, `lint-area`); `compact-context` unchanged.
- Profiles: `fastapi-angular`, `blank`.
