# Module 01 — Python Engineering (Weeks 1–2)

> **What this module owns:** production-grade Python. Not "how to write a for loop" — how to write Python that runs in a real ML system without surprising you.

---

## Why This First

Most ML engineers write Python that works in a notebook and breaks in production. The gap is not knowledge — it's discipline. This module installs the discipline.

By the end, your code is typed, tested, packaged, async-aware, and recoverable from failure. You write Python the way a senior engineer reviews it.

---

## Concepts (in learning order)

### 1. The modern Python toolchain
- `uv` (or `poetry`) instead of `pip + venv`
- `pyproject.toml` as the single source of truth
- Lock files (why), virtualenv isolation (why)
- **Depth target:** create a new project from scratch, lock dependencies, publish to TestPyPI

### 2. Type hints and `mypy`
- Basic types: `int`, `str`, `list[int]`, `dict[str, Any]`
- Generic types, `TypeVar`, `Protocol`
- `Optional`, `Union`, the `|` syntax
- `mypy --strict` as a CI gate
- **Depth target:** type-annotate a 200-line script and pass `mypy --strict`

### 3. Object-oriented Python (real OOP)
- Classes, inheritance, composition
- `dataclasses` and `@dataclass(frozen=True)`
- Pydantic models — when to use over dataclasses
- Abstract base classes (`abc`)
- **Depth target:** design a small data-loading library with 3 ABC + 5 implementations

### 4. Functional patterns and iterators
- Generators — memory-efficient pipelines
- `itertools`, `functools`
- List/dict/set comprehensions vs generator expressions
- `map`, `filter`, `reduce` (and when to avoid them in Python)
- **Depth target:** write a streaming aggregation over a 5GB CSV using only generators

### 5. AsyncIO basics
- `async def`, `await`, the event loop
- `asyncio.gather`, `asyncio.create_task`
- `httpx` async vs `requests` sync — when each fits
- `asynccontextmanager`
- **Depth target:** call 1000 URLs concurrently with proper timeout handling

### 6. Error handling at the engineering level
- Exception hierarchy, custom exception classes
- `try`/`except`/`else`/`finally` semantics
- Retry with exponential backoff (write it yourself)
- Resource cleanup with context managers
- **Depth target:** write a retry decorator with jitter + exponential backoff, no library

### 7. Logging like a professional
- `logging` module (NOT print)
- Structured logging (JSON formatter)
- Log levels (DEBUG, INFO, WARNING, ERROR, CRITICAL) and when each fits
- Correlation IDs across a request
- **Depth target:** convert an existing print-based script to structured JSON logging

### 8. Testing (pytest)
- `pytest` basics — fixtures, parametrize, marks
- Mocking with `unittest.mock` and `pytest-mock`
- Testing async code (`pytest-asyncio`)
- Test coverage with `coverage.py`
- **Depth target:** 90% coverage on the data-loading library from Concept 3

### 9. Packaging and distribution
- `setup.py` is dead, `pyproject.toml` is alive
- `src/` layout vs flat layout
- Building wheels, publishing to PyPI
- Internal package distribution (private indices)
- **Depth target:** publish a small library to TestPyPI, install it in a fresh venv

### 10. CLI tools and configuration
- `argparse` vs `click` vs `typer`
- Configuration: env vars, `.env`, `pydantic-settings`
- 12-factor config principles
- **Depth target:** turn the data-loading library into a CLI tool with 3 subcommands

---

## Curated Resources

Pick one primary, do not multi-source.

### Primary
**[Fluent Python, 2nd ed (Luciano Ramalho)](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056348/)** — the only Python book worth reading cover-to-cover at this level. Read Ch 1, 5, 7, 8, 11, 17, 21.

### Async deep-dive
**[Real Python — Async IO in Python: A Complete Walkthrough](https://realpython.com/async-io-python/)** — single best free resource on asyncio.

### Type hints
**[Python typing official docs](https://docs.python.org/3/library/typing.html)** + **[mypy strict mode docs](https://mypy.readthedocs.io/en/stable/command_line.html#cmdoption-mypy-strict)**.

### Skip
- W3Schools, GeeksForGeeks for Python — below the level needed
- "Learn Python in 7 days" YouTube tutorials — useless at this stage
- Reading 5 different books in parallel

---

## Real Challenges

**Pick at least 2. Push to a public repo. These are the deliverables for this module.**

### Challenge 1 — Streaming aggregation
- **Task:** given a 5GB CSV (synthetic — generate it) of `(timestamp, region, value)`, compute `(region, average_value)` for the past 7 days
- **Constraint:** memory usage stays under 200 MB. Use generators only — no pandas, no DuckDB.
- **Deliverable:** a Python module + tests + README, deployable as a CLI tool

### Challenge 2 — Concurrent API client
- **Task:** call a public API (e.g., GitHub `/repos/{user}/{repo}` for 1000 repos) concurrently
- **Constraints:** rate limit aware, retry on 429/5xx with exponential backoff, write results as Parquet
- **Deliverable:** async script + retry decorator + tests + structured logging

### Challenge 3 — Library packaging
- **Task:** package one of the above two as a `pip install`-able library
- **Constraints:** `pyproject.toml`, `mypy --strict` passes, `pytest` passes, 90% coverage, published to TestPyPI
- **Deliverable:** a public GitHub repo with CI workflow (GitHub Actions) running mypy + pytest on push

### Challenge 4 — Configuration system
- **Task:** build a config loader that reads from `.env`, environment variables, and CLI args (in that priority order)
- **Constraints:** uses `pydantic-settings`, validated at startup, fails fast on invalid config
- **Deliverable:** a small library + tests + 1 page of README docs

### Challenge 5 — Production-grade retry decorator
- **Task:** write `@retry(max_attempts=3, backoff_base=2.0, jitter=True, retry_on=(ConnectionError, TimeoutError))`
- **Constraints:** type-hinted, tested with pytest's monkey-patching for time, structured logging on each retry
- **Deliverable:** a single-file library + tests + a benchmark script

---

## Microsoft Cert Mapping

This module aligns with **Course 1: Foundations of AI and Machine Learning** of the [Microsoft AI & ML Engineering Professional Certificate](https://www.coursera.org/professional-certificates/microsoft-ai-and-ml-engineering).

That course covers AI vocabulary, Python basics for ML, and the Microsoft Azure context. Run it in parallel — it's lighter than this module, so use it as Saturday-morning content while the heavy work happens here.

---

## Definition of Done

- [ ] All 10 concepts understood (you can explain each on a whiteboard)
- [ ] At least 2 Real Challenges completed and pushed to a public repo
- [ ] One blog post published (bilingual): "10 Python skills senior ML engineers expect"
- [ ] Microsoft Course 1 completed (or in flight, if certificate cadence is slower)
- [ ] Module 01 row checked off in `progress.md`

---

## Anti-Patterns

- Treating `print` as a logging strategy
- Using `requests` (sync) where async would help — and hand-waving the difference
- Skipping type hints because "I know what types my code uses"
- Skipping tests because "it works on my machine"
- Importing pandas to do anything that 5 lines of generator code would do better
- Spending 4 weeks on this module instead of 2 — depth is the goal, but pace also matters

---

## What This Module Replaces

- The "I sort of know Python" gap that recruiters detect in 30 seconds
- The "my code only runs on my machine" anxiety
- The temptation to skip foundations and "just learn TensorFlow"
