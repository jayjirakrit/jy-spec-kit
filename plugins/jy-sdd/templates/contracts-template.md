# API Contract: [Resource/Feature Name]

<!--
  ACTION REQUIRED: One file per resource/router touched by this feature, under
  contracts/. If this feature only extends an endpoint already documented by an
  earlier feature, use the "Delta contract" variant at the bottom instead of
  restating the unchanged parts.
  Stack-neutral: naming, error envelope and layering rules come from the constitution
  and the area knowledge files, not from this template.
-->

[One line: which provider area/module this extends, e.g. "Extends the existing
`/accounts` resource (`<provider area>`: handler → service)."]

Naming and error-envelope conventions: per the constitution / project guide
([state them in one line, e.g. "camelCase JSON keys; errors are `{ "detail": "string" }`"]).

## `[METHOD] [/resource/path]`

[One line: what this endpoint does + the FR(s) from `spec.md` it satisfies.]

**Request**: `[application/json | multipart/form-data | query only]`

[Table of fields or JSON body schema — field, required, type, notes. Cite the FR each
field/constraint traces back to.]

**Response 200** — `application/json`

```json
[Example response body]
```

[Which provider-side models/schemas this maps to, and whether they are new or reused.]

**Response 4xx** — `application/json`

```json
[Error body per the project's error envelope]
```

[Which request-level conditions trigger a 4xx, and how that is distinguished from any
per-entity condition reported inside a 200 response.]

## Consumer usage

One entry per consuming area (use its area id):

- **[area id]** — `[file path]`: [method signature] — [how it calls this endpoint, e.g.
  fields sent, headers].
- **[area id]** — `[file path]`: [how the response is consumed — what renders or happens
  on success and on each error].

---

## Delta contract variant

When a feature only adds to or modifies an already-documented endpoint, do not restate
the full contract. Instead:

```markdown
# API Contract Delta: [Feature Name]

Extends `specs/[base-feature]/contracts/[base]-api.md` — same endpoint, same response
envelope. Only the additions below; everything not mentioned here is unchanged.

## `[METHOD] [/resource/path]`

[Only the new/changed request fields, response fields, or error cases.]

## Consumer usage

[Only what changed in each consuming area — new params, new state, etc.]
```
