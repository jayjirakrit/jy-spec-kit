# Angular frontend knowledge

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference feature win on any conflict; edit this copy to record repo conventions.
Check `package.json` / `angular.json` for the real Angular version first: older apps may
still use NgModules, `*ngIf`/`*ngFor` and constructor injection. Match what the repo does.

## Structure

- One folder per feature (`features/<name>/`): component, template, service, models.
  Shared UI and utilities live in a `shared/` or `core/` area; features don't import each
  other.
- A feature talks to the backend only through its own service. Components never call
  `HttpClient` directly.

## Idioms (modern Angular)

- **Standalone components**; list dependencies in `imports`. `ChangeDetectionStrategy.OnPush`.
- **Signals** for local state (`signal`, `computed`, `effect` sparingly); `toSignal` to
  bridge RxJS. Keep derived state in `computed`, not in extra writable signals.
- `inject()` for dependencies; `input()` / `output()` for component APIs.
- Template control flow `@if`, `@for` (always with `track`), `@switch`; prefer it over
  structural directives if the version supports it.
- **HTTP**: typed `HttpClient` methods with an explicit response model; services return
  Observables or signals, no `any`. Cross-cutting concerns (auth header, error mapping,
  base URL) go in functional interceptors, not each service.
- **Forms**: typed reactive forms; show validation feedback per control, disable submit
  while pending, and guard against duplicate submit.
- **Routing**: lazy-load features with `loadComponent` / `loadChildren`; route guards as
  functions.
- Every async view has loading, empty, error and success states.

## Pitfalls

- Manual `subscribe()` without teardown leaks: use the `async` pipe, `toSignal`, or
  `takeUntilDestroyed()`.
- Nested subscribes: flatten with `switchMap` / `concatMap` / `exhaustMap` (the last one for
  submit buttons).
- Mutating an object held in an OnPush input or signal: create a new reference.
- `@for` without `track` or with a non-unique key causes DOM churn.
- Hard-coded API URLs, colours, spacing, copy: use the environment config, design tokens
  and the project's i18n mechanism.
- Don't edit generated API clients by hand if the repo generates them.

## Accessibility

Semantic elements first; labels bound to inputs; visible focus; keyboard operable; error
messages linked with `aria-describedby`; don't convey state by colour alone.

## Testing

- Component tests with `TestBed`, querying the DOM by role/text rather than internals.
- Services tested with `provideHttpClientTesting()` + `HttpTestingController`: assert the
  URL, method, body and each documented error response.
- Cover loading / error / success states and form validation for each feature.
- Run in non-watch mode in gates (`--watch=false`).

## Verification beyond unit tests

Start the dev server against the backend (or a stub of the contract) and walk the feature
in a real browser: golden path, validation errors, a failed API call, and the neighbouring
screens for regressions. Check the console for errors.

## Design snippets (`design.md`)

`ts` blocks for the service (request assembly, endpoint, field names) and component (state,
submit/validation); an `html` block for the template showing idle / pending / error /
success states and disabled rules. Siblings get "Differs from X".
