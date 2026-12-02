# Odoo web client (OWL) knowledge (Odoo 19.0, Owl 2)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference component win on any conflict; edit this copy to record repo
conventions. Targets **Odoo 19.0** (Owl 2, native ES modules, Hoot for JS unit tests).
Confirm the version in the addons' `__manifest__.py`; if the repo is on another release,
say so in the constitution and adjust this file. Legacy widgets and Owl 1 patterns from
older releases don't apply: don't copy them from older addons. When unsure, read the core
source in `odoo/addons/web/static/src/` (same path layout as your imports).

- ES modules: import with full addon paths (`import { Component } from "@odoo/owl"`,
  `import { registry } from "@web/core/registry"`, `import { useService } from "@web/core/utils/hooks"`).
  `<addon>/static/src/x/y.js` becomes module `@<addon>/x/y`. Files under `static/src` are ES
  modules without a header; keep `/** @odoo-module **/` only if the surrounding files do.
- The list view is `list` (`registry.category("views")`, `<list>` arch), not `tree`.
- Backend routes called with `rpc("/route", params)` (`@web/core/network/rpc`) are
  `type="jsonrpc"` controllers in 19.0; model calls go through the `orm` service. Public
  model methods marked `@api.private` can't be called from the client.
- View modifiers (`invisible`, `readonly`, `required`, `column_invisible`) and domains are
  Python expressions evaluated **in the browser** against the record; no server round-trip.

## Where frontend code lives

Inside each addon: `<module>/static/src/...`, mirroring the core layout (`views/`,
`fields/`, `services/`, `components/`), `static/tests/` (Hoot tests, tours), and QWeb
templates in `*.xml` next to the JS. Files reach the browser only through the **asset
bundles** declared in `__manifest__.py` `assets`:

| Bundle | For |
|---|---|
| `web.assets_backend` | the backend web client; custom addons append here (`'my_addon/static/src/**/*'`) |
| `web.assets_frontend` | website and portal pages |
| `web.assets_unit_tests` | Hoot test files |
| `web.assets_tests` | tours |
| `web.report_assets_common` / `_pdf` | QWeb report styling |

A file not listed in a bundle (or matched by a listed glob) never loads. Bundle directives
`('include' | 'remove' | 'prepend' | 'before' | 'after' | 'replace', ...)` adjust order;
files load in addon dependency order, so your addon must `depends` on what it extends.

## Extending the web client (least invasive first)

| Need | Mechanism |
|---|---|
| Behaviour on one view only | spread the core descriptor, swap `Controller`/`Renderer`/`Model`, register it under a new key, set `js_class="my_key"` on the arch root |
| New field widget | `registry.category("fields").add("my_widget", { component, supportedTypes, extractProps, ... })`, used via `widget="my_widget"` |
| Non-field element in a form | `registry.category("view_widgets")` + `<widget name="..."/>` |
| Client action / systray / service | `actions` / `systray` / `services` registries |
| Replace a registry entry | `.add(key, value, { force: true })` (otherwise `DuplicatedKeyError`) |
| Change a class everywhere | `patch(Class.prototype, { setup() { super.setup(...arguments); ... } })` |
| Change static members | `patch(Class, { components: { ...Class.components, X } })` |
| Change markup | `<t t-inherit="web.X" t-inherit-mode="extension">` with `xpath`; `primary` mode makes a new template |
| Change the server-provided arch | `ir.ui.view` inheritance (backend) |

```js
// js_class example: only this list gets the custom controller
export class MyListController extends ListController {
    async openRecord(record, options) {
        if (!record.data.can_open) return;          // field must be in the arch
        return super.openRecord(record, options);
    }
}
registry.category("views").add("my_addon_list", { ...listView, Controller: MyListController });
```

- Prefer `js_class` over `patch()`. Patch only when behaviour must apply everywhere, always
  call `super`, and patch the **prototype** for instance methods. Patches of core classes
  can break silently on Odoo point releases: re-test them after updating `odoo/`.
- Never edit `odoo/addons/web` directly.
- A field the JS reads from `record.data` must be in the view arch (it can be
  `column_invisible="1"` / `invisible="1"`), or it is `undefined` and the logic silently
  misbehaves.

## Idioms

- Components: `class X extends Component { static template = "module.X"; static components = {...}; static props = {...}; setup() {...} }`.
  Declare `props` (types, `optional: true`); never use the constructor. Prop validation
  only runs in debug/test mode, so test in `?debug=assets`.
- State: `useState` for component state; change nested state through the reactive object,
  never mutate props. Derive values in getters instead of copying state. Share state down
  the tree with `useSubEnv` / `useChildSubEnv`, not globals.
- Lifecycle in `setup()`: `onWillStart` (async data), `onWillUpdateProps`,
  `onMounted`/`onWillUnmount` (listeners; always clean up, or use `useBus` /
  `useExternalListener`), `useRef`, `useEffect` with explicit dependencies.
- **Services** via `useService("orm" | "action" | "notification" | "dialog" | "ui" | ...)`;
  never `fetch`/XHR directly. New services: `{ dependencies: [...], async: ["method"], start(env, deps) {...} }`
  registered in `registry.category("services")`; list promise-returning methods in `async`
  so a late response never reaches a destroyed component.
- **Data**: prefer `orm.webSearchRead(model, domain, { specification })` /
  `orm.webRead(model, ids, { specification })` with an explicit field specification
  (recursive for relational fields) over `searchRead` with field lists; `orm.call` for
  business methods. Request only the fields you need; never loop RPCs per record.
- **Field widgets** take `standardFieldProps` (`name`, `record`, `readonly`, `id`), read
  `props.record.data[props.name]` and write `props.record.update({ [name]: value })`; they
  never call the ORM for their own value. Extra fields go in `fieldDependencies` /
  `relatedFields`. Formatting and parsing use the `formatters` / `parsers` registries.
- **Actions**: `action.doAction(xmlidOrDict, options)`; for `<button type="object">` the
  view saves the record first (`doActionButton`). Return action dicts from the server when
  the target depends on data.
- **Dialogs and feedback**: `dialog.add(Component, props, { onClose })` (or
  `useOwnedDialogs` so they close with the component), `ConfirmationDialog`,
  `notification.add(message, { type })`. Server `UserError` / `ValidationError` /
  `AccessError` already show as dialogs: don't catch and re-display them.
- Reuse core components (`Dropdown`, `Dialog`, `Pager`, `AutoComplete`, `SelectMenu`,
  `TagsList`, `DateTimeInput`, `Notebook`) and utilities (`debounce`, `KeepLast`, `Mutex`)
  instead of writing new ones. Dates use **luxon**; jQuery is legacy (website only).
- Templates: QWeb with `t-if`, `t-foreach` (always `t-key`), `t-on-*`, `t-out` (escaped;
  `markup()` only for trusted HTML), `t-props`, `t-slot`; inherit core templates with
  `t-inherit` + `t-inherit-mode="extension"` and xpaths.
- Translations: `_t("...")` (`@web/core/l10n/translation`) in JS and translatable text in
  templates; no hard-coded copy.
- Every async view has loading, empty, error and success states; surface errors through
  the `notification`/`dialog` services rather than `console` only.
- **Security**: access is enforced on the server (ACLs, record rules, guards in model
  methods). Client-side checks (hidden buttons, blocked clicks, greyed rows) are UX only.

## Pitfalls

- Missing `t-key` on `t-foreach`, or non-unique keys.
- Event listeners added in `onMounted` without removal in `onWillUnmount`.
- Mutating `props` or sharing mutable objects between components.
- Forgetting to add a new file/template to the manifest `assets` (it silently never loads).
- Patching core methods without calling `super`, or patching what a registry hook offers.
- A field used in JS that isn't in the arch (see above).
- Hard-coded model/field names that drift from the backend: they are the contract.
- Stale assets: use debug mode (`?debug=assets`) while developing; upgrade the module or
  clear bundles when changes seem ignored.
- Mixing legacy widget code with Owl in versions that still carry both.

## Accessibility

Semantic elements and labels; keyboard-operable custom controls (`useHotkey`,
`data-hotkey`); visible focus; announce async status/errors; don't convey state by colour
alone; use Odoo's existing SCSS variables and Bootstrap utility classes, not ad-hoc colours.

## Testing

- JS unit tests use **Hoot** (`*.test.js` under `static/tests/`, `import { test, expect }
  from "@odoo/hoot"`), shipped in the `web.assets_unit_tests` bundle and run in a browser at
  `/web/tests?module=<module>`; a Python `HttpCase` calling `browser_js` on that URL makes
  them part of the backend test run. Helpers come from `@web/../tests/web_test_helpers`:
  `defineModels` (mock models), `onRpc` (intercept a route or method), `mockService`,
  `mountView` (a view from an arch string, ideal for `js_class` controllers),
  `mountWithCleanup`, `contains(selector).click()`. Copy the repo's existing example for the
  exact wiring (QUnit is the pre-18 runner; don't use it for new tests).
- Demo data isn't loaded by default in 19.0: tours and `HttpCase` tests create the records
  they need.
- **Tours** (`registry.category("web_tour.tours")`, `steps: () => [...]` with string `run`
  actions such as `"click"` / `"edit value"`; `@odoo/hoot-dom` helpers are available in tours)
  drive real flows and are started from Python `HttpCase.start_tour(...)`, so they run with
  the backend test command.
- Assert what the user sees; mock RPC at the service boundary, asserting the model,
  method and arguments the contract documents.
- Lint: ESLint with the repo's Odoo config; the edit hook auto-fixes files under `static/src`.

## Verification beyond unit tests

Run the server, upgrade the module, open the web client with `?debug=assets` (unminified,
source maps, Owl dev mode), and walk the feature as a user with the right group: golden
path, validation/permission errors, a failing RPC, and neighbouring screens for
regressions. Check the browser console (module loader errors list missing or cyclic
modules; `odoo.__WOWL_DEBUG__.root` is the root component) and the server log.

## Design snippets (`design.md`)

`js` blocks for the component (props, state, key handlers), the service/registry entry and
any `patch` or `js_class` descriptor; an `xml` block for the QWeb template showing idle /
loading / error / success branches, and the arch line that selects a `js_class` or widget.
Include the manifest `assets` line when a decision lives there.
