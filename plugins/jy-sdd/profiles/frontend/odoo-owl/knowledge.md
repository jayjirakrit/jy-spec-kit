# Odoo web client (OWL) knowledge (Odoo 18.0, Owl 2)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference component win on any conflict; edit this copy to record repo
conventions. Targets **Odoo 18.0** (Owl 2, native ES modules, Hoot for JS unit tests).
Confirm the version in the addons' `__manifest__.py`; if the repo is on another release,
say so in the constitution and adjust this file. Legacy widgets and Owl 1 patterns from
older releases don't apply: don't copy them from older addons.

- ES modules: import with full addon paths (`import { Component } from "@odoo/owl"`,
  `import { registry } from "@web/core/registry"`, `import { useService } from "@web/core/utils/hooks"`).
  Keep the `/** @odoo-module **/` header only if the surrounding files do.
- The list view is `list` (`registry.category("views")`, `<list>` arch), not `tree`.

## Where frontend code lives

Inside each addon: `<module>/static/src/...` (components, services, fields, views),
`static/tests/` (JS tests, tours), and QWeb templates in `*.xml` next to the JS. Files
reach the browser only through the **asset bundles** declared in `__manifest__.py`
`assets` (e.g. `web.assets_backend`, `web.assets_frontend`, `web.assets_tests`). A file
not listed in a bundle (or matched by a listed glob) never loads.

## Idioms

- Components: `class X extends Component { static template = "module.X"; static props = {...}; setup() {...} }`.
  Declare `props` (types, optional markers); register templates in XML with the same name.
- State: `useState` for component state; change nested state through the reactive object,
  never mutate props. Derive values in getters instead of copying state.
- Lifecycle in `setup()`: `onWillStart` (async data), `onMounted`/`onWillUnmount`
  (listeners; always clean up), `useRef`, `useEffect` with explicit dependencies.
- Use **services** via `useService("orm" | "action" | "notification" | "dialog" | ...)`;
  never `fetch`/XHR directly. Data: `orm.searchRead`, `orm.call`, `orm.read`. Request only
  the fields you need.
- Extend, don't fork: register in the right **registry** (`registry.category("fields" |
  "views" | "actions" | "services" | "main_components").add(...)`) and use `patch()` for
  small core tweaks, with a clear reason. Prefer a new component over patching.
- Templates: QWeb with `t-if`, `t-foreach` (always `t-key`), `t-on-*`, `t-esc`/`t-out`;
  inherit core templates with `t-inherit` + `t-inherit-mode="extension"` and xpaths.
- Translations: `_t("...")` in JS and translatable text in templates; no hard-coded copy.
- Every async view has loading, empty, error and success states; surface errors through
  the `notification`/`dialog` services rather than `console` only.

## Pitfalls

- Missing `t-key` on `t-foreach`, or non-unique keys.
- Event listeners added in `onMounted` without removal in `onWillUnmount`.
- Mutating `props` or sharing mutable objects between components.
- Forgetting to add a new file/template to the manifest `assets` (it silently never loads).
- Patching core methods without calling `super`, or patching what a registry hook offers.
- Hard-coded model/field names that drift from the backend: they are the contract.
- Stale assets: use debug mode (`?debug=assets`) while developing; upgrade the module or
  clear bundles when changes seem ignored.
- Mixing legacy widget code with Owl in versions that still carry both.

## Accessibility

Semantic elements and labels; keyboard-operable custom controls; visible focus; announce
async status/errors; don't convey state by colour alone; use Odoo's existing SCSS variables
and Bootstrap utility classes, not ad-hoc colours.

## Testing

- JS unit tests use **Hoot** (`*.test.js` under `static/tests/`, `import { test, expect }
  from "@odoo/hoot"`), shipped in the `web.assets_unit_tests` bundle and run in a browser at
  `/web/tests?module=<module>`; a Python `HttpCase` calling `browser_js` on that URL makes
  them part of the backend test run. Copy the repo's existing example for the exact wiring
  (QUnit is the pre-18 runner; don't use it for new tests).
- **Tours** (`registry.category("web_tour.tours")`) drive real flows and are started from
  Python `HttpCase.start_tour(...)`, so they run with the backend test command.
- Assert what the user sees; mock RPC at the service boundary, asserting the model,
  method and arguments the contract documents.
- Lint: ESLint with the repo's Odoo config; the edit hook auto-fixes files under `static/src`.

## Verification beyond unit tests

Run the server, upgrade the module, open the web client in debug mode, and walk the feature
as a user with the right group: golden path, validation/permission errors, a failing RPC,
and neighbouring screens for regressions. Check the browser console and the server log.

## Design snippets (`design.md`)

`js` blocks for the component (props, state, key handlers), the service/registry entry and
any `patch`; an `xml` block for the QWeb template showing idle / loading / error / success
branches. Include the manifest `assets` line when a decision lives there.
