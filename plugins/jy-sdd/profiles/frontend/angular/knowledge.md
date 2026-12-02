# Angular frontend knowledge (Angular 22)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference feature win on any conflict; edit this copy to record repo conventions.
Targets **Angular 22** (TypeScript strict mode). Confirm in `package.json`
(`@angular/core`); if the repo is on another release, say so in the constitution and adjust
this file. Items marked v22+ don't exist in 20/21; most of the rest applies from v20. Older
apps may still use NgModules, `*ngIf`/`*ngFor`, decorator inputs and constructor injection:
match what the repo does.

## Structure

- One folder per feature (`features/<name>/`): component, template, service, models.
  Shared UI and utilities live in a `shared/` or `core/` area; features don't import each
  other.
- A feature talks to the backend only through its own service. Components never call
  `HttpClient` directly.
- Keep components small and focused on one responsibility; split presentational pieces out
  of the routed (container) component. Prefer inline templates for small components; for
  external templates/styles use paths relative to the component's `.ts` file.

## TypeScript

- `strict` type checking on (`strict`, `strictTemplates` in `angularCompilerOptions`).
- Let inference work when the type is obvious; annotate public APIs and response models.
- No `any`; use `unknown` and narrow it when the type is genuinely uncertain.

## Idioms (modern Angular)

- **Standalone components** only, no new NgModules. Don't write `standalone: true` (the
  default since v20). List only what the template uses in `imports` (`AsyncPipe`,
  `DatePipe`, `NgOptimizedImage`, ...); never import `CommonModule`.
- **Change detection**: `OnPush` everywhere. In v22+ it is the default, so don't set
  `changeDetection` explicitly; on older versions set `ChangeDetectionStrategy.OnPush`.
- **Component API**: `input()` / `input.required()` and `output()` functions, not
  `@Input`/`@Output`. Two-way bindings use `model()` with `[(prop)]`, not an
  input/output pair.
- **Host bindings** go in the `host` object of `@Component` / `@Directive`; don't use
  `@HostBinding` / `@HostListener`.
- **Dependency injection**: `inject()`, not constructor parameters. Services have one
  responsibility. New singleton services use `@Service` (v22+); before that,
  `@Injectable({ providedIn: 'root' })`.
- **Signals** for state: `signal` for local state, `computed()` for derived state,
  `linkedSignal()` for state that derives from other signals but can also be set locally
  (e.g. a selection reset when its list changes). Change with `set` / `update`, never
  `mutate`; keep transformations pure. Use `effect` sparingly (side effects only, not to
  copy state). `toSignal` / `toObservable` bridge RxJS.
- **Templates**: native control flow `@if`, `@for` (always with `track`), `@switch`, never
  `*ngIf` / `*ngFor` / `*ngSwitch`. Use `[class.x]` / `[class]` and `[style.x]` /
  `[style]` bindings, not `ngClass` / `ngStyle`. Keep logic out of templates (move it to
  `computed`); the `async` pipe for observables. Templates can't reach globals such as
  `new Date()` or `Math`: expose them from the component.
- **Images**: `NgOptimizedImage` (`ngSrc`, with `width`/`height` or `fill`) for all static
  images; it doesn't support inline base64 images.
- **HTTP**: typed `HttpClient` methods with an explicit response model; services return
  Observables or signals, no `any`. Cross-cutting concerns (auth header, error mapping,
  base URL) go in functional interceptors, not each service.
- **Forms**: new forms use Signal Forms (`@angular/forms/signals`, stable in v22+:
  signal-based state, typed field access, schema validation). Otherwise typed reactive
  forms, not template-driven ones. Show validation feedback per control, disable submit
  while pending, and guard against duplicate submit.
- **Routing**: lazy-load every feature with `loadComponent` / `loadChildren`; guards and
  resolvers as functions.
- Every async view has loading, empty, error and success states.

## Pitfalls

- Manual `subscribe()` without teardown leaks: use the `async` pipe, `toSignal`, or
  `takeUntilDestroyed()`.
- Nested subscribes: flatten with `switchMap` / `concatMap` / `exhaustMap` (the last one for
  submit buttons).
- Mutating an object held in an input or signal: create a new reference (`update`).
- `@for` without `track` or with a non-unique key causes DOM churn.
- `effect` used to sync one signal into another: use `computed` or `linkedSignal`.
- Copying legacy patterns (`CommonModule`, `ngClass`, decorator inputs, `*ngIf`) from older
  files or blog posts into new code.
- Hard-coded API URLs, colours, spacing, copy: use the environment config, design tokens
  and the project's i18n mechanism.
- Don't edit generated API clients by hand if the repo generates them.

## Accessibility

Required, not optional: every screen must pass AXE checks and meet WCAG AA, including
focus management (move focus on route change and into/out of dialogs), colour contrast
and correct ARIA attributes. Semantic elements first; labels bound to inputs; visible
focus; keyboard operable; error messages linked with `aria-describedby`; announce async
status; don't convey state by colour alone.

## Testing

- Component tests with `TestBed`, querying the DOM by role/text rather than internals;
  set inputs with `fixture.componentRef.setInput(...)`.
- Services tested with `provideHttpClientTesting()` + `HttpTestingController`: assert the
  URL, method, body and each documented error response.
- Cover loading / error / success states and form validation for each feature.
- Run in non-watch mode in gates (`--watch=false`). Add an AXE check (e.g. `axe-core` in
  component or e2e tests) if the repo has one.

## Verification beyond unit tests

Start the dev server against the backend (or a stub of the contract) and walk the feature
in a real browser: golden path, validation errors, a failed API call, keyboard-only use,
and the neighbouring screens for regressions. Run an AXE scan and check the console for
errors.

## Design snippets (`design.md`)

`ts` blocks for the service (request assembly, endpoint, field names) and component (inputs,
signals, computed state, submit/validation); an `html` block for the template showing idle /
pending / error / success states and disabled rules. Siblings get "Differs from X".
