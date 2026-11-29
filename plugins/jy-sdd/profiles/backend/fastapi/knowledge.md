# FastAPI backend knowledge

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference code win on any conflict; edit this copy to record repo conventions.
Check `pyproject.toml` / `requirements*.txt` for the real versions before assuming
Pydantic v1 vs v2 or sync vs async SQLAlchemy.

## Layering

- **Router** (`APIRouter`): HTTP only: parse input, call a service, shape the response,
  map domain errors to status codes. No business rules, no queries.
- **Service**: business rules and orchestration; plain functions/classes with no FastAPI
  imports, so they unit-test without a client.
- **Persistence** (repository / ORM models): queries and transactions only.
- Pydantic **schemas** (request/response) are separate from ORM models; never return an
  ORM object without a `response_model`, or internal fields leak.

## Idioms

- Declare `response_model` and `status_code` on every route; use `response_model_exclude_unset`
  only when the contract says so.
- Inject shared concerns with `Depends`: db session, current user, settings, pagination.
  Auth and permission checks are dependencies, not code inside handlers.
- Validate at the boundary with Pydantic (`Field` constraints, enums, `Annotated`); don't
  re-validate in services what the schema guarantees.
- Errors: raise `HTTPException` (or a domain exception plus a registered
  `exception_handler`) with the error shape the contract defines. One error shape per API.
- Config via `pydantic-settings`, read once, injected; never `os.environ` inside handlers.
- Startup/shutdown resources (pools, clients) in a `lifespan` handler, not module globals.
- Naming bridge: if the API uses camelCase and Python uses snake_case, do it once in a
  shared base schema (`alias_generator` + `populate_by_name`), not per field.
- File uploads: `UploadFile`, enforce size/type limits, never trust the client filename.

## Async pitfalls

- `async def` routes must not call blocking code (sync DB driver, `requests`, heavy CPU):
  it stalls the event loop. Use `def` (runs in a threadpool) or an async driver.
- Don't mix sync and async sessions in one request path.
- `BackgroundTasks` are best-effort and die with the process; durable work needs a queue.

## Other pitfalls

- Mutable default arguments / module-level state shared across requests.
- Forgetting `await` returns a coroutine, which serialises as garbage or errors late.
- CORS: configure explicit origins; `allow_origins=["*"]` with credentials is invalid.
- Migrations (Alembic): one reversible migration per schema change; never edit applied ones.
- Don't log request bodies, tokens or PII.

## Testing

- `pytest` with `TestClient` (or `httpx.AsyncClient` for async); fixtures for app, client,
  db session (rolled back per test).
- Replace dependencies with `app.dependency_overrides`, never by monkeypatching internals.
- Test layers: service unit tests (rules, edge cases), API tests (status codes, response
  shape, error shape per the contract), persistence tests only for non-trivial queries.
- Assert the contract: status, body shape, and each documented error case.

## Verification beyond unit tests

Run the app (`uvicorn <module>:app`), then exercise each changed endpoint with a real
request (`curl` / `/docs`) for the golden path and one documented error. Confirm the
generated OpenAPI matches `contracts/*.md`.

## Design snippets (`design.md`)

Python blocks, one per key file: the route signature with `response_model` and
dependencies, the service rule, and the schema. Show error mapping and transaction
boundaries; skip imports and boilerplate.
