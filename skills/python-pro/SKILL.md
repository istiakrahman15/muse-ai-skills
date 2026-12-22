---
name: python-pro
description: Write production Python: typing, packaging, async, testing, and performance. Use when writing, reviewing, or debugging Python code, scripts, or APIs.
category: backend-and-apis
---

# Python Pro

## Overview

Production Python is typed, tested, and boring in the best way: small functions,
explicit errors, dependencies pinned, and formatting handled by tools instead of
arguments. The language is easy to start and easy to make unmaintainable; this
skill is about the habits that keep a Python codebase fast to change.

## When to use

- Writing or reviewing Python services, scripts, CLIs, or data pipelines.
- Adding type hints, tests, or packaging to an existing project.
- Debugging performance, memory, or async concurrency problems.
- Choosing between stdlib and third-party libraries.

## Core concepts

- **Type hints everywhere public.** Annotate function signatures and dataclass
  fields; run mypy or pyright in CI. Hints are documentation that cannot drift.
  Prefer `X | None` over `Optional[X]` on modern Python, and `collections.abc`
  types (`Sequence`, `Mapping`) for parameters you only read.
- **Dataclasses and pydantic for data.** Plain dicts passed between functions
  hide their shape. Use `@dataclass(slots=True)` internally and pydantic models
  at API boundaries where validation matters.
- **Errors are values you design.** Raise specific exceptions with context;
  never bare `except:` and never swallow errors silently. Catch the narrowest
  exception you can actually handle, and let the rest propagate with a traceback.
- **Context managers for resources.** Files, locks, connections, and temp dirs
  belong in `with` blocks. If you open it, the same scope closes it.
- **Async only where it pays.** `asyncio` helps I/O-bound concurrency; it does
  not speed up CPU work (use processes) and it infects callers. Never block the
  event loop with sync I/O or `time.sleep` inside a coroutine.
- **Comprehensions with limits.** A comprehension is for transforming a
  collection, not for side effects or nested logic. If it needs two `for`
  clauses and a condition, write the loop.
- **Packaging with pyproject.toml.** One `pyproject.toml`, a lockfile, and a
  virtualenv per project. Pin direct dependencies; let the lockfile pin the rest.
  `uv` or `pip-tools` both beat hand-edited requirements files.

## Workflow

1. Reproduce first: a failing test or a minimal script before the fix.
2. Write the smallest change that passes, then refactor with tests green.
3. Run formatter and linter (ruff format + ruff check) before committing.
4. Type-check the touched modules; fix new errors, note pre-existing ones.
5. Benchmark before optimizing: `cProfile` or `py-spy` first, guess never.

## Testing

- pytest with fixtures over setup methods; parametrize instead of copy-pasting.
- Test behavior at boundaries: empty input, huge input, malformed input.
- Mock at the edges (network, clock, filesystem), not your own functions.
- A bug fix without a regression test is a loan you will repay.

## Pitfalls

- Mutable default arguments (`def f(x=[])`) share state between calls.
- Late-binding closures in loops capture the variable, not the value.
- `is` for equality with strings/ints works until it does not; use `==`.
- Import-time side effects make modules slow and untestable; guard with
  `if __name__ == "__main__":`.
- String formatting in logging calls wastes cycles; use lazy `%s` args.

## Checklist

- [ ] Public functions typed, mypy/pyright clean on touched files
- [ ] No bare except, no swallowed errors, resources in `with`
- [ ] Tests cover the change and the failure mode it fixes
- [ ] Dependencies pinned, lockfile updated, no unused imports
- [ ] Profiled before any performance claim
