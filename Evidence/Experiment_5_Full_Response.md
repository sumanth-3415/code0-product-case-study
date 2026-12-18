# Experiment 5 -- Repository Structure Exploration

FastAPI is a framework repository, not a single application. Its core
package implements the framework; tests, documentation, examples, and
tooling live alongside it.

## Verified repository structure

  -----------------------------------------------------------------------
  Path                                Responsibility
  ----------------------------------- -----------------------------------
  `fastapi/`                          Framework implementation:
                                      application setup, routing,
                                      dependency injection, request
                                      handling, validation integration,
                                      and related functionality.

  `fastapi/dependencies/`             Dependency graph models and
                                      utilities for building and
                                      resolving `Depends()` declarations.

  `fastapi/openapi/`                  OpenAPI schema generation,
                                      including route-to-operation
                                      conversion.

  `tests/`                            Automated tests for framework
                                      behaviour, organised by feature.

  `docs/`                             User-facing documentation.

  `docs_src/`                         Example code used by the
                                      documentation and tutorial tests.

  `scripts/` and `pyproject.toml`     Project tooling and configuration.
  -----------------------------------------------------------------------

## Suggested reading path

A useful reading path is:

1.  Start at `fastapi/applications.py` for `FastAPI` creation and setup.
2.  Follow route registration into `fastapi/routing.py`.
3.  Inspect `fastapi/dependencies/utils.py` for dependency resolution.
4.  Inspect `fastapi/openapi/utils.py` for schema generation.
5.  Use a matching test under `tests/` to see the behaviour exercised.
6.  Consult `docs_src/` for user-facing examples.

## Conclusion

This is the verified repository organisation and a suggested exploration
order---not a claim that every contributor follows this exact path.
