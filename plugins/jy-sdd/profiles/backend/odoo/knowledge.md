# Odoo server framework knowledge (Odoo 19.0)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference module win on any conflict; edit this copy to record repo conventions.
Targets **Odoo 19.0** (Python 3.10+). Confirm in `__manifest__.py` `version` (`19.0.x.y.z`)
and `odoo/release.py`; if the repo is on another release, say so in the constitution and
adjust this file. Never edit Odoo core or Enterprise code; everything goes in custom addons.
When unsure how something works, read the vendored core (`odoo/orm/`, `odoo/addons/base`,
`odoo/addons/web/models/models.py`) rather than guessing from blog posts.

## 19.0 specifics

19.0 includes the Odoo Online 18.1-18.4 changes, so several 18.0 habits are now deprecated.
Older addons, blog posts and the repo's own pre-19 code still show them; don't copy them.

- **Constraints and indexes** are model attributes whose name starts with `_`:
  `_check_dates = models.Constraint("CHECK (date_end >= date_start)", "End before start")`,
  `_partner_idx = models.Index("(partner_id, state)")`, and `models.UniqueIndex(...)`.
  The SQL object is named `{table}_{attribute}`. Don't write new `_sql_constraints` lists.
- **Domains**: build and combine them with `Domain` (`from odoo.fields import Domain`;
  `Domain.AND([...])`, `Domain.OR([...])`, `Domain('state', '=', 'done') & ~other`,
  `Domain.TRUE` / `Domain.FALSE`). `odoo.osv` (including `expression.AND/OR`) is deprecated.
  Domains accept dynamic dates (e.g. `today`, relative offsets); prefer them over computing
  dates in Python for filters. `any` / `not any` take a sub-domain on a relational field.
- **Environment**: use `self.env.cr`, `self.env.context`, `self.env.uid`, `self.env.user`;
  `record._cr`, `record._context` and `record._uid` are deprecated.
- **Grouping**: `_read_group(domain, groupby, aggregates)` in backend code (returns tuples,
  e.g. `[(stage, 12, 40.0)]` for `['stage_id']`, `['__count', 'hours:sum']`);
  `formatted_read_group` when a client needs the formatted public result. `read_group` is
  deprecated. Field attribute `aggregator=` replaces `group_operator=`.
- **Access checks**: `check_access(op)`, `has_access(op)` (boolean) and
  `_filtered_access(op)` (allowed subset). `check_access_rights` / `check_access_rule` are
  deprecated aliases.
- **RPC exposure**: every public method (no leading `_`) is callable over RPC by any
  logged-in user; access rights apply to what it touches, but the body runs. Mark public
  helpers that must not be with `@api.private`; keep internal methods `_`-prefixed. Mark
  pure-read RPC methods `@api.readonly` so they can run on a read-only (replica) cursor.
- **Controllers**: `@http.route(..., type="jsonrpc")`; `type="json"` is a deprecated alias.
  Pure-read routes take `readonly=True`.
- **External API**: integrations use the JSON-2 API (`/json/2/...`, API key auth). The
  `/xmlrpc`, `/xmlrpc/2` and `/jsonrpc` endpoints are deprecated and scheduled for removal
  in Odoo 20; don't build new integrations on them.
- **Demo data** is no longer loaded by default. Tests must create their own records, or the
  gate must load demo explicitly (`--with-demo`) if the repo relies on it.
- **Users and groups**: on `res.users` the groups field is `group_ids` (was `groups_id`);
  groups belong to a `res.groups.privilege` (`privilege_id`, replacing the old category).
  Confirm field names on `res.users` / `res.groups` in core before referencing them.
- **Field `search=` methods**: the ORM normalises operators first (equality on booleans
  arrives as `in` / `not in` with a set of values). Handle the operators you support, return
  `NotImplemented` for the rest, and return a `Domain`.
- Still true from 17/18: no `attrs=`/`states=` in views (use `invisible="..."`,
  `readonly="..."`, `required="..."`, `column_invisible="..."`, evaluated on the client),
  `<list>` not `<tree>` (`view_mode` `list`), no `name_get()` (override
  `_compute_display_name`; search via `_search_display_name` / `_rec_names_search`),
  x2many writes with `Command` (`Command.create/update/link/set`), not magic tuples or a
  plain id list.
- Translatable strings: `self.env._("...")` (or `_` from `odoo`).
- Manifest `version` must start with `19.0.`; JS files are native ES modules in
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
  report/                # QWeb report templates + ir.actions.report
  data/ demo/            # records loaded at install / demo only
  migrations/<ver>/      # pre-/post-/end- migration scripts
  tests/                 # test_*.py, imported in tests/__init__.py
  static/                # web assets (see the frontend knowledge file)
```

- Every new file must be imported (`__init__.py`) and every data/view file listed in
  `__manifest__.py` `data`, in dependency order (security first, then views, then menus).
- Declare real `depends`: they set load order, `_inherit` MRO order and asset order. A
  `ref('other_module.xmlid')` needs `other_module` in `depends`, fully qualified.
- `external_dependencies` (`{'python': [...], 'bin': [...]}`) for anything outside Odoo.

## Models and inheritance

| Pattern | Declaration | Use |
|---|---|---|
| Extension | `_inherit = 'a'` (no `_name`) | change model `a` in place; `super()` chains in module order |
| Prototype | `_name = 'b'`, `_inherit = 'a'` | new model and table copying `a` |
| Mixin | `_inherit = ['mail.thread', 'mail.activity.mixin']` | chatter, tracking, activities |
| Delegation | `_inherits = {'res.partner': 'partner_id'}` | composition; child exposes the parent's fields |

- `Model` (table), `TransientModel` (wizards, vacuumed automatically), `AbstractModel`
  (mixins and service-like models, no table). `_table_query` makes a read-only SQL-view
  model for reports; `init()` is the hook for SQL views and extra indexes.
- `_description` is required. Technical names `snake_case`; Many2one `*_id`, x2many `*_ids`.
- Useful class attributes: `_order`, `_rec_name`, `_rec_names_search`, `_parent_store`
  (fast `child_of`), `_check_company_auto` with `check_company=True` fields on
  multi-company models.
- A many2many declared on both models must name the **same** `relation`, `column1` and
  `column2` (swapped on the other side), or the ORM creates two tables that don't agree.

## Fields

- Pick the attribute instead of writing code: `required`, `index` (`True`,
  `'btree_not_null'`, `'trigram'` for `ilike` search), `copy=False`, `tracking=True`
  (needs `mail.thread`), `groups='module.xmlid'` (hides the field from others),
  `company_dependent=True`, `aggregator='sum'`, `group_expand` (empty kanban columns),
  `ondelete=` on Many2one (`'restrict'` / `'cascade'` / `'set null'`, chosen deliberately).
- `Monetary` needs a `currency_field`; `Float` takes `digits=` or a `decimal.precision` name;
  datetimes are naive UTC in the DB.
- `translate=True` fields are stored as JSONB per language, and **domains on them match the
  current user's language**. Never identify records by a translated name (stage names,
  categories): use an XML id or a boolean/selection flag.
- `Selection` extension uses `selection_add` with an `ondelete` mapping.
- `Properties` / `PropertiesDefinition` hold user-defined fields (definition on the parent,
  values on the child).

## ORM idioms

- **Computed fields**: `@api.depends(...)` listing every dependency (dotted paths allowed);
  assign the field on **every** record of `self` or the ORM raises. `store=True` only when you
  need to search, group or sort by it; `search=` makes a non-stored field searchable;
  `inverse=` makes it writable; `@api.depends_context('company')` for context-dependent
  values; `precompute=True` to compute before insert. `related='a.b'` is the shorthand.
- **Constraints**: `@api.constrains` for Python rules (only **direct** field names trigger
  it, not dotted paths); `models.Constraint` / `models.UniqueIndex` for DB rules.
  `@api.onchange` is UI-only convenience (forms only), never a guarantee.
- **CRUD overrides**: `create` uses `@api.model_create_multi` and a `vals_list`; every
  `create`/`write`/`unlink` override calls `super()`. Put pre-delete checks in
  `@api.ondelete(at_uninstall=False)` methods rather than overriding `unlink`. Overriding
  `read` also changes what the web client loads (`web_read` calls `read`).
- **Batch**: work on recordsets; no `search`/`browse` inside loops. Use `mapped`,
  `filtered`, `filtered_domain`, `grouped`, `_read_group`, `search_fetch`, `search_count`
  and batch writes. Field access prefetches for the whole recordset.
- **Context**: `with_context`, `with_user`, `with_company`; `active_test=False` for archived
  records; `default_<field>` keys feed create defaults.
- **Raw SQL** only when the ORM can't: use `self.env.execute_query(SQL(...))` (flushes the
  fields it references) with parameters. With `cr.execute`, flush the affected models first
  and `invalidate_model` / `invalidate_recordset` after writing.
- **Errors**: `UserError` (business rule), `ValidationError` (constraint), `AccessError`,
  `RedirectWarning` (with a button to the fix), not bare exceptions. Any of them rolls back
  the whole request. Don't `commit()` or catch broad exceptions inside business methods.
- **Caching**: `@ormcache('arg', 'self.env.uid', ...)` must list every input that changes
  the result in its key, and return immutable values (a mutated cached list corrupts it).
  Clear with `self.env.registry.clear_cache()`.
- **Settings**: `ir.config_parameter` (`sudo().get_param(key, default)`, cached) and
  `res.config.settings` fields with `config_parameter=`. Sequences via
  `ir.sequence.next_by_code` (`no_gap` serialises writers: use only when legally required).

## Transactions and side effects

- A request is retried up to 5 times on serialization/concurrency
  errors, so `create`/`write` overrides and controllers can run more than once. Side effects
  outside the database (HTTP calls, files, immediate emails) go in
  `self.env.cr.postcommit.add(fn)` or the mail queue, never inline.
- Cron jobs that process large sets must batch and report progress (`_commit_progress`) so
  they don't hit `limit_time_real_cron`; repeated timeouts deactivate the job. Wake a cron
  early with `cron._trigger(at)`. Cron pauses while modules are being installed/upgraded.

## Security (part of the task)

| Layer | Mechanism |
|---|---|
| Model ACL | `ir.model.access.csv`, one row per relevant group; union across a user's groups. No row = nobody (except superuser) |
| Record rules | `ir.rule`. **Global rules (no group) are ANDed; group rules are ORed**, then ANDed with the globals. Group rules can only widen access; narrowing for one group needs a global rule whose domain is `[(1, '=', 1)]` for everyone else |
| Field | `groups=` on the field |
| Multi-company | `company_id`, `check_company=True`, company rules using `company_ids` |
| Menus/views | `groups` on menus, actions and view nodes: UI only, never a security boundary |
| RPC surface | `_` prefix / `@api.private` |

- Rule domains are Python (`user`, `company_ids`, `time` in scope) and cached per user;
  a typo in a global rule affects every user, so test it with a normal user.
- Group membership is transitive through `implied_ids`; check with
  `self.env.user.has_group('module.xmlid')`.
- `sudo()` bypasses ACLs, rules and field groups (not constraints): narrow it to the smallest
  recordset, justify it, and never return sudo'd data to the client unfiltered.
- Controllers: `auth="user"` by default; `auth="public"` only with explicit checks; keep
  CSRF on for browser POST routes; validate and cast all params. Record-typed URL args are
  access-checked and become `NotFound` for public users.
- Client-side checks (hidden buttons, greyed rows) are UX only: every RPC can be replayed.

## Views, actions and data

- Extend views with `inherit_id` + `xpath`/`position` (`inside|after|before|replace|attributes|move`),
  anchored on stable elements (`name` attributes); don't replace whole views.
  `mode="primary"` creates a new view from the parent. Give every record a stable XML `id`.
- A field that client code reads (modifiers, a JS widget, a `js_class` controller) must be in
  the arch, even if `column_invisible="1"` / `invisible="1"`, or the client never fetches it.
- Actions: `ir.actions.act_window` (`target` `current`/`new`), `ir.actions.server` when the
  action must be computed at runtime, `ir.actions.report`, `ir.actions.client` (JS tag).
  Methods return action dicts built from `self.env['ir.actions.act_window']._for_xml_id(...)`.
  `binding_model_id` puts an action in the Action/Print menu.
- Data files: `noupdate="1"` for records users may edit (created on install only); demo data
  in `demo/` only. Records a module creates are deleted when it is uninstalled.
- Upgrades: bump `version` and add `migrations/<version>/{pre,post,end}-*.py`
  (`migrate(cr, version)`) for renames, type changes and data fixes. `_auto_init` adds and
  alters columns but **never drops** them.

## Reports

- `ir.actions.report` with `report_type="qweb-pdf"`; templates wrap docs in
  `web.html_container` and `web.external_layout`. Extra values come from
  `_get_report_values(docids, data)` on an `AbstractModel` named
  `report.<module>.<template>`. In QWeb use `t-out` (escaped; pass `Markup` only for
  trusted HTML).
- PDFs need `wkhtmltopdf` (patched Qt 0.12.x) and host fonts; non-Latin labels (e.g. Thai)
  print as boxes on a host without the font.

## Contracts

For the SDD `contracts/*.md`, the interface between the backend and the web client is the
model fields and public methods called over RPC (`orm` service / `call_kw`; not
`@api.private`), plus any `http.route` endpoints. Document model, field names/types, method
signature, access group and error behaviour. Model/field names are the public API once the
client uses them. The web client loads data with `web_read`, `web_search_read`,
`web_read_group` and `web_save`; overrides of `read`/`write` affect all of them.

## Testing

- `odoo.tests.common`: `TransactionCase` (logic, rolled back per test), `HttpCase`
  (controllers, tours, JS suites), `Form` for onchange/modifier flows. Use
  `@tagged('post_install', '-at_install')` when other modules must be loaded.
- Users: `new_test_user(env, login, groups='module.group_xmlid')`, `with_user(...)` and
  `@users('login', ...)` (runs the test as each user). Cover every rule with an allowed and a
  denied case (`assertRaises(AccessError)`).
- Performance: `assertQueryCount(n)` with `@warmup` for batch code; `freeze_time` for dates.
- Run: `python odoo-bin -d <db> -u <module> --test-enable --test-tags /<module> --stop-after-init`
  (or `/<module>:Class.method`) on a throwaway database; read the log for tracebacks, not
  only the exit code. Demo data isn't loaded by default: create test records in `setUpClass`.

## Pitfalls

- Missing `@api.depends` entries give stale stored values; empty recordset vs `False` checks.
- `self.ensure_one()` before using singleton fields in non-batch methods.
- Changing a field type/name needs a migration script; adding a stored computed field on
  a big table recomputes at install.
- Python changes need a server restart (or `--dev=reload`); field, view, data and security
  changes need a module upgrade (`-u`).
- Hard-coded record ids or translated names; use `self.env.ref('module.xml_id')`.
- Side effects inside retried code (see Transactions); `sudo()` results leaking to the client.
- Domains, filters or groupings on fields hidden by a `read` override can still leak values.
- Deprecation warnings in the log (`_sql_constraints`, `odoo.osv`, `read_group`, `record._cr`,
  `type="json"`, `group_operator`, `check_access_rights`) mean pre-19 code: fix them in the
  files you touch.

## Verification beyond unit tests

Start the server, update the module (`-u`), then exercise the feature as a real user in
the web client with the right group: golden path, a denied-access case, and an invalid
input. Check the server log for warnings. `?debug=1` shows failing rule names in access
errors.

## Design snippets (`design.md`)

`python` blocks per key model/method/controller (fields, depends, constraint, access),
and `xml` for security rows, record rules and view inheritance. Show the decision, skip
imports.
