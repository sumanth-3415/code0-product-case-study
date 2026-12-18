# Experiment 4 -- Test Discovery in FastAPI

FastAPI's tests live under `tests/`, with focused files for behaviours
such as query validation and dependency injection. To discover tests,
start from the implementation or behaviour, find the relevant test file
and function, then inspect its setup, request, and assertions.

## Examples from this repository

-   `tests/test_query.py` covers query validation, including:
    -   `test_query_int`
    -   `test_query_int_query_42`
    -   `test_query_int_query_42_5`
    -   `test_query_int_query_baz`
-   `tests/test_dependency_overrides.py` covers dependency overrides.
-   `tests/test_dependency_cache.py` includes:
    -   `test_sub_counter`
    -   `test_sub_counter_no_cache`
-   `tests/test_dependency_contextmanager.py` covers synchronous and
    asynchronous dependency context-manager behaviour.

## Discover tests without running them

Use pytest collection to see what a file contains without running its
tests:

``` powershell
python -m pytest --collect-only -q tests/test_query.py
```

## Run one test by its node ID

``` powershell
python -m pytest -q tests/test_query.py::test_query_int
```

For a change to dependency resolution, select tests according to the
behaviour touched---such as overrides, caching, or generator
cleanup---rather than assuming one test file covers every effect.

**Evidence note:** These are repository test references and example
commands. Code0 stated that it had not run these tests.
