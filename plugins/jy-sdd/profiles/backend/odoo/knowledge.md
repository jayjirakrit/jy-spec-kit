# Odoo server framework knowledge (Odoo 18.0)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference module win on any conflict; edit this copy to record repo conventions.
Targets **Odoo 18.0** (Python 3.10+). Confirm in `__manifest__.py` `version` (`18.0.x.y.z`)
and `odoo/release.py`; if the repo is on another release, say so in the constitution and
adjust this file. Never edit Odoo core or Enterprise code; everything goes in custom addons.

## 18.0 specifics

- Views: `attrs=` and `states=` are gone; use direct `invisible="..."`, `readonly="..."`,
  `required="..."` expressions. The list view tag is `<list>` (not `<tree>`) and
  `view_mode` uses `list`.
- `name_get()` is gone: override `_compute_display_name` (depends on the fields it uses).
  `name_search` customisation goes through `_search_display_name`.
- Grouping: use `_read_group` (and `read_group` only for widgets that still need it); write
  x2many values with `Command` (`Command.create/update/link/set`), not magic tuples.
- Translatable strings: `from odoo import _` works; `self.env._("...")` is also available.
- Manifest `version` must start with `18.0.`; new JS files are native ES modules in
  `static/src` (see the frontend knowledge file).

## Module layout

```
<module>/
  __manifest__.py        # name, depends, data (load order matters), assets
  models/                # one file per model, imported in models/__init__.py
  views/                 # XML views, actions, menus
  security/              # ir.model.access.csv, groups and record rules (XML)
  controllers/           # http routes
  wizards/               # TransientModel + view
  data/ demo/            # records loaded at install / demo only
  migrations/<ver>/      # pre-/post-/end- migration scripts
  tests/                 # test_*.py, imported in tests/__init__.py
  static/                # web assets (see the frontend knowledge file)
```

- Every new file must be imported (`__init__.py`) and every data/view file listed in
  `__manifest__.py` `data`, in dependency order (security before views that need groups).
- Declare real `depends`; don't rely on a module happening to be installed.

## ORM idioms

- Models: `_name` for new, `_inherit` to extend (never copy-paste core). `_description`
  required. Technical names `snake_case`; Many2one `*_id`, x2many `*_ids`.
- Computed fields: `@api.depends(...)` with every dependency listed, assign on every record
  of `self` in the compute; `store=True` only when you need to search/group by it.
- Constraints: `@api.constrains` for Python rules, `_sql_constraints` for DB rules.
  `@api.onchange` is UI-only convenience, never a guarantee.
- Create overrides use `@api.model_create_multi` and call `super()`.
- Work on recordsets: no `search`/`browse` inside loops; use `mapped`, `filtered`,
  `read_group`/`_read_group`, and batch writes.
- Visible text through `_()`; user errors via `UserError` / `ValidationError`, not bare
  exceptions.
- Raw SQL only when the ORM can't, always parameterised; flush/invalidate caches around it.
- Don't `commit()` or catch broad exceptions inside business methods.

## Security (part of the task)

- Every new model needs an `ir.model.access.csv` row per relevant group; no row = nobody
  (except superuser) can use it.
- Row-level rules via `ir.rule` records; multi-company models need `company_id` and rules.
- `sudo()` bypasses access: narrow it to the smallest recordset and justify it. Never
  `sudo()` on behalf of an unauthenticated route without explicit checks.
- Controllers: pick `auth="user"` by default; `auth="public"` only with explicit checks;
  keep CSRF on for browser POST routes; validate and cast all params.

## Views and data

- Extend views with `inherit_id` + `xpath`/`position`, anchored on stable elements; don't
  replace whole views. Give every record a stable XML `id`.
- Use the 18.0 syntax from "18.0 specifics" above; don't copy `attrs`/`<tree>` from older
  blog posts or older addons in the repo.
- Data files: `noupdate="1"` for records users may edit; demo data in `demo/` only.

## Contracts

For the SDD `contracts/*.md`, the interface between the backend and the web client is the
model fields and methods called over RPC (`orm` service / `call_kw`), plus any
`http.route` endpoints. Document model, field names/types, method signature, access
group and error behaviour. Model/field names are the public API once the client uses them.

## Testing

- `odoo.tests.common`: `TransactionCase` (logic, rolled back per test), `HttpCase`
  (controllers, tours), `Form` for onchange/UI-like flows. Use
  `@tagged('post_install', '-at_install')` when other modules must be loaded.
- Test as the right user (`with_user`) to cover access rules, including a denied case.
- Run: `python odoo-bin -d <db> -u <module> --test-enable --test-tags /<module> --stop-after-init`
  on a throwaway database; read the log for tracebacks, not only the exit code.

## Pitfalls

- Missing `@api.depends` entries give stale stored values; empty recordset vs `False` checks.
- `self.ensure_one()` before using singleton fields in non-batch methods.
- Changing a field type/name needs a migration script; adding a stored computed field on
  a big table recomputes at install.
- Python changes need a server restart; XML/data changes need a module upgrade (`-u`).
- Hard-coded record ids; use `self.env.ref('module.xml_id')`.

## Verification beyond unit tests

Start the server, update the module (`-u`), then exercise the feature as a real user in
the web client with the right group: golden path, a denied-access case, and an invalid
input. Check the server log for warnings.

## Design snippets (`design.md`)

`python` blocks per key model/method/controller (fields, depends, constraint, access),
and `xml` for security rows and view inheritance. Show the decision, skip imports.
