# FastAPI backend knowledge (Pydantic v2, SQLAlchemy 2.0, Python 3.11+)

Framework idioms for the area engineer and the solution-architect. The constitution and
the repo's reference code win on any conflict; edit this copy to record repo conventions.
Targets **FastAPI with Pydantic v2 + pydantic-settings, SQLAlchemy 2.0 and Python 3.11+**.
Confirm in `pyproject.toml` / `requirements*.txt`; if the repo is on Pydantic v1, sync
SQLAlchemy or older Python, say so in the constitution and adjust this file.

## Structure: by domain, not by file type

```
src/
  <domain>/                 # e.g. auth, posts, payments
    router.py               # endpoints only
    schemas.py              # Pydantic request/response models
    models.py               # DB models
    service.py              # business logic
    dependencies.py         # route dependencies (validation, auth)
    exceptions.py           # domain exceptions (PostNotFound)
    constants.py            # constants and error codes
    config.py               # this domain's BaseSettings
    utils.py                # non-business helpers
    client.py               # only for wrappers around an external service
  config.py  database.py  exceptions.py  models.py  pagination.py   # global
  main.py                   # creates the app, includes routers
tests/<domain>/
alembic/
```

- Don't create `routers/`, `crud/`, `models/` folders spanning all domains. A new feature
  goes in its own domain package, or extends one.
- Cross-domain imports use the module, aliased:
  `from src.auth import service as auth_service`, `from src.posts.constants import ErrorCode as PostsErrorCode`.

## Layering

- **Router**: HTTP only: parse input, call a service, shape the response, map domain errors
  to status codes. No business rules, no queries.
- **Service**: business rules and orchestration; no FastAPI imports, so it unit-tests
  without a client.
- **Persistence** (models + queries): queries and transactions only.
- Pydantic **schemas** are separate from DB models; never return a DB object without a
  `response_model`, or internal fields leak.

## Pydantic

- Use Pydantic validation as far as it goes: `Field(min_length, max_length, pattern, ge)`,
  `EmailStr`, `AnyUrl`, `StrEnum` for choices, `X | None` for optional fields. Don't
  re-validate in services what the schema guarantees.
- One shared base model (e.g. `CustomModel` in `src/schemas.py` or `src/models.py`) that
  every schema inherits: `model_config = ConfigDict(populate_by_name=True)`, the
  camelCase↔snake_case `alias_generator` if the API needs one, and a single datetime
  serialisation rule (timezone-aware ISO 8601, naive treated as UTC). Do it once, not per
  field.
- Custom checks: `@field_validator` / `@model_validator` raising `ValueError`, which
  FastAPI turns into a detailed 422 response.
- Settings: `pydantic-settings` `BaseSettings`, **split per domain** (`AuthConfig` in
  `src/auth/config.py`, global `Config` in `src/config.py` with typed DSNs such as
  `PostgresDsn`), instantiated once per module and injected or imported; never
  `os.environ` inside handlers. Secrets only from settings, never literals.

## Dependencies

- Use `Depends` (with `Annotated[...]`) for shared concerns: db session, current user,
  settings, pagination.
- **Validation that needs the DB goes in a dependency**: `valid_post_id(post_id) -> Post`
  loads the record or raises `PostNotFound`, and every route on that resource reuses it.
  Chain them: `valid_owned_post` depends on `valid_post_id` and the JWT dependency and
  checks ownership. Auth and permission checks are dependencies, not code in handlers.
- A dependency runs **once per request** even if several dependencies use it, so split
  logic into small reusable ones.
- Prefer `async def` dependencies; a sync dependency runs in the threadpool, which is
  wasted overhead for non-I/O work.
- Use the same path parameter name for the same resource across routes (`profile_id`, not
  `creator_id` in one place) so dependencies chain.

## Routes and REST

- Resource paths, nested where it reads naturally (`/courses/{course_id}/chapters`), plural
  nouns, correct verbs and status codes.
- Declare `response_model` and `status_code` on every route, plus `summary`, `tags`,
  `description` and `responses={404: {"model": ErrorOut, "description": ...}}` for the
  documented errors. Use `response_model_exclude_unset` only when the contract says so.
- Returning a Pydantic object from a route doesn't skip work: FastAPI re-validates it
  against `response_model`. Return the response schema directly, don't build a model just to
  have it rebuilt, and keep validators free of side effects.
- Hide the OpenAPI docs outside allowed environments:
  `FastAPI(openapi_url="/openapi.json" if settings.ENVIRONMENT in SHOW_DOCS else None)`.
- Errors: raise domain exceptions mapped by a registered `exception_handler` (or
  `HTTPException`) to the error shape the contract defines. One error shape per API.
- Startup/shutdown resources (pools, clients) in a `lifespan` handler, not module globals.
- CORS: explicit origins from settings; `allow_origins=["*"]` with credentials is invalid.
- File uploads: `UploadFile`, enforce size/type limits, never trust the client filename.

## Async and background work

- `async def` routes run on the event loop: they must only do non-blocking I/O (async DB
  driver, `httpx.AsyncClient`, `await asyncio.sleep`). One blocking call (`time.sleep`,
  `requests`, a sync DB driver) stalls every request.
- `def` routes run in a threadpool: fine for blocking I/O, but the pool is finite.
- A sync SDK inside an async route: `await run_in_threadpool(client.call, ...)`
  (`fastapi.concurrency`).
- CPU-heavy work helps from neither async nor threads (GIL): send it to worker processes
  or a task queue.
- `BackgroundTasks` run in-process after the response, with no retries and no visibility;
  they are lost if the worker dies. Only for short (<1 s), droppable work. Anything that
  must happen (emails that matter, payments, long jobs, schedules) goes to a queue
  (Celery, Arq, RQ).
- Don't mix sync and async sessions in one request path.

## Database

- **SQL first**: let the database do joins, filtering, aggregation and even nested JSON
  (`json_build_object`); don't load rows to aggregate in Python. Map the result to schemas.
- New code uses SQLAlchemy 2.0 async (`AsyncSession`, `async_sessionmaker`, `select()`).
- Explicit constraint naming on `MetaData(naming_convention=...)`:
  `ix: %(column_0_label)s_idx`, `uq: %(table_name)s_%(column_0_name)s_key`,
  `ck: %(table_name)s_%(constraint_name)s_check`, `fk: %(table_name)s_%(column_0_name)s_fkey`,
  `pk: %(table_name)s_pkey`, so Alembic can drop and rename them reliably.
- Table naming: `lower_snake_case`, singular (`post`, `post_like`), module prefix for
  grouped tables (`payment_account`, `payment_bill`), FKs `<table>_id`, datetimes `*_at`,
  dates `*_date`.
- **Alembic**: one static, reversible migration per schema change (only data may be
  dynamic), with a descriptive slug; file template
  `%%(year)d-%%(month).2d-%%(day).2d_%%(slug)s` gives `2026-12-02_post_content_idx.py`.
  Never edit applied migrations.

## Other pitfalls

- Mutable default arguments / module-level state shared across requests.
- Forgetting `await` returns a coroutine, which serialises as garbage or errors late.
- Hard-coded secrets in code or examples (e.g. a literal JWT secret).
- Don't log request bodies, tokens or PII.

## Testing

- **Async from day one**: `httpx.AsyncClient(transport=ASGITransport(app=app), base_url="http://test")`
  in an async fixture, tests marked `@pytest.mark.asyncio` (or the repo's anyio setup).
  Fixtures for app, client and a db session rolled back per test.
- Replace dependencies with `app.dependency_overrides[dep] = fake` in a fixture that clears
  them afterwards; never monkeypatch internals.
- Test layers: service unit tests (rules, edge cases), API tests (status codes, response
  shape, each documented error), persistence tests only for non-trivial queries.
- Lint and format with **ruff** (`ruff check --fix src`, `ruff format src`) instead of
  black/isort/autoflake.

## Verification beyond unit tests

Run the app (`uvicorn src.main:app`), then exercise each changed endpoint with a real
request (`curl` / `/docs` locally) for the golden path and one documented error. Confirm the
generated OpenAPI matches `contracts/*.md`.

## Design snippets (`design.md`)

Python blocks, one per key file: the route signature with `response_model` and
dependencies, the validating dependency, the service rule, and the schema. Show error
mapping and transaction boundaries; skip imports and boilerplate.
