# React frontend knowledge

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference feature win on any conflict; edit this copy to record repo conventions.
Check `package.json` for the real React version, bundler (Vite, Next, CRA) and the data
and state libraries already in use. Use those; don't introduce a second one.

## Structure

- One folder per feature (`features/<name>/`): components, hooks, API functions, types.
  Shared UI lives in `components/` or `shared/`; features don't import each other.
- A feature calls the backend only through its own typed API module (and the query hooks
  built on it). Components never call `fetch` directly.

## Idioms

- Function components and hooks only. Props typed with an explicit interface; no `any`.
- State placement: local `useState`/`useReducer` first; lift only when two siblings need
  it; context for genuinely app-wide values (auth, theme), not as a store.
- **Server state is not client state.** Use the repo's data layer (TanStack Query, SWR,
  RTK Query, router loaders) for fetching, caching, invalidation and mutation status.
  Don't copy fetched data into `useState`.
- Derive values during render instead of syncing them with `useEffect`.
- `useEffect` is for synchronising with external systems (subscriptions, timers, DOM
  APIs). Always return cleanup; list real dependencies.
- Forms: controlled inputs, or the repo's form library; schema validation shared with the
  API types where possible; disable submit while pending and prevent duplicate submit.
- Lists need stable `key`s (ids, never array index for reorderable lists).
- Every async view has loading, empty, error and success states; wrap risky subtrees in
  an error boundary.
- Code-split routes with `React.lazy` + `Suspense`.

## Pitfalls

- Stale closures in effects/callbacks; missing or over-broad dependency arrays.
- Fetching in `useEffect` without cancelling (`AbortController`) causes races on fast
  navigation.
- New object/array/function props each render defeating `memo`: memoise only after
  measuring.
- Mutating state or props instead of creating new values.
- Hard-coded API URLs, colours, spacing, copy: use env config, design tokens and the
  project's i18n mechanism.
- `dangerouslySetInnerHTML` with unsanitised data; tokens in `localStorage` unless the
  constitution allows it.

## Accessibility

Semantic elements before ARIA; labels tied to inputs; visible focus and logical order;
keyboard operable custom controls; announce async status/errors (`role="status"` /
`role="alert"`); don't convey state by colour alone.

## Testing

- React Testing Library: query by role / label / text, interact with `userEvent`, assert
  what the user sees; avoid testing implementation details or hook internals.
- Mock the network at the boundary (MSW or the repo's equivalent), asserting request
  shape and each documented error response.
- Cover loading / error / success states and form validation per feature.
- Gates must run non-interactively (no watch mode).

## Verification beyond unit tests

Start the dev server against the backend (or a stub of the contract) and walk the feature
in a real browser: golden path, validation errors, a failed API call, and neighbouring
screens for regressions. Check the console for warnings (keys, act, effect loops).

## Design snippets (`design.md`)

`tsx`/`ts` blocks for the API module (request assembly, endpoint, field names), the query
or mutation hook, and the component (state, submit/validation, the idle / pending / error
/ success branches). Siblings get "Differs from X".
