# Experiment 1 -- Application Creation and Route Registration

## Application creation

A FastAPI application starts when user code creates an instance:

``` python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items")
def read_items():
    return {"items": []}
```

`FastAPI` is defined in `fastapi/applications.py:54`; its constructor is
`FastAPI.__init__()` at line 70. During initialization, it creates an
`APIRouter` (`applications.py`, around lines 1000--1035), configures
exception handlers and middleware, then calls `setup()`. That setup
registers built-in OpenAPI and documentation routes when enabled.

When Python evaluates `@app.get("/items")`, `FastAPI.get()`
(`applications.py:1794`; delegation at line 2165) returns a decorator by
calling `self.router.get(...)`. The router's `APIRouter.get()`
(`fastapi/routing.py:3666`) delegates to `api_route()` with
`methods=["GET"]`. When Python applies the returned decorator to
`read_items`, the inner decorator calls `APIRouter.add_api_route()`
(`routing.py:3151, 3265–3320`).

`add_api_route()` creates an `APIRoute`, adds it to the router's route
collection, and marks the routes as changed. During route construction,
`_populate_api_route_state()` (`routing.py:1054`) prepares route
metadata, including path/method matching, dependency information,
request-body fields, and response-model fields.
`APIRoute.get_route_handler()` (`routing.py:1328`) then configures the
request handler that will run when a request matches the route.

## Registration flow

``` text
FastAPI()
  → initialize APIRouter and application handlers
  → @app.get("/items")
  → FastAPI.get()
  → APIRouter.get()
  → APIRouter.api_route()
  → returned decorator receives read_items
  → APIRouter.add_api_route()
  → construct and register APIRoute
```

The endpoint is registered when the decorator is applied to the
function---not when `FastAPI()` is first created.
