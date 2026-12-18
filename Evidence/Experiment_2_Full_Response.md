# Experiment 2 -- Dependency Injection Tracing

## Dependency injection trace

FastAPI resolves dependencies in two phases: it builds a dependency
graph when a route is registered, then resolves that graph for each
request.

### 1. Declare a dependency

In an endpoint signature, `Depends(dependency)` creates dependency
metadata (`fastapi/param_functions.py`, `Depends()`), using the
`Depends` class in `fastapi/params.py`.

Example:

``` python
def read_items(user=Depends(get_user)):
    ...
```

### 2. Build the graph during route registration

`APIRoute` in `fastapi/routing.py` analyses the endpoint signature. It
calls `get_dependant()` in `fastapi/dependencies/utils.py`, which uses
`analyze_param()` to identify `Depends` parameters and recursively
builds sub-dependencies. Each node is represented by a `Dependant` in
`fastapi/dependencies/models.py`.

### 3. Resolve dependencies for a request

The route's request handler (`get_request_handler()`) in
`fastapi/routing.py` calls `solve_dependencies()` in
`fastapi/dependencies/utils.py`. The resolver walks the graph, extracts
and validates request values, and calls dependency functions. Nested
dependencies are resolved recursively; dependency overrides are applied
here, and results may be cached per request.

### 4. Handle dependency styles and errors

Synchronous and asynchronous dependencies are invoked appropriately.
Generator dependencies use `_solve_generator()` and an exit stack so
their cleanup runs after request processing. Validation errors are
collected and raised as `RequestValidationError`; FastAPI's handler in
`fastapi/exception_handlers.py` returns HTTP 422.

### 5. Call the endpoint and finish the response

Once dependencies resolve, `run_endpoint_function()` in
`fastapi/routing.py` invokes the endpoint. The handler then serializes
the result and exits dependency context managers, triggering generator
cleanup.

## Call chain

``` text
Depends() in endpoint signature
  → APIRoute registration
  → get_dependant() / analyze_param()
  → Dependant graph
  → request handler
  → solve_dependencies()
  → dependency functions and nested dependencies
  → endpoint function
  → response serialization and dependency cleanup
```

## Relevant repository tests

Relevant tests identified by Code0 include:

-   `tests/test_dependency_overrides.py` -- dependency overrides.
-   `tests/test_dependency_cache.py` -- dependency caching.
-   `tests/test_dependency_contextmanager.py` -- generator dependencies.
-   `tests/test_dependency_yield_scope.py` -- generator dependency
    scopes and cleanup.

These are repository tests identified as relevant; they were not run for
this explanation.
