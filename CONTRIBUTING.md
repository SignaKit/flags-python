# Contributing to SignaKit Flags — Python SDK

## Requirements

- Python 3.11+

## Getting Started

```bash
git clone https://github.com/SignaKit/flags-python.git
cd flags-python
pip install -e ".[dev]"
```

## Running Tests

```bash
pytest
```

## Linting and Type Checking

```bash
ruff check src tests
mypy
```

## Project Structure

```
src/signakit_flags/
  __init__.py           # Public exports
  client.py             # Main client — flag resolution public API
  user_context.py       # User context builder
  evaluator.py          # Flag evaluation algorithm
  audience_matcher.py   # Audience rule matching
  hasher.py             # MurmurHash3 for deterministic user bucketing
  config_manager.py     # Config fetching, ETag caching, polling
  bot_patterns.py       # Bot detection (100+ user-agent patterns)
  types.py              # All data models and types
  constants.py          # SDK-wide constants

tests/
  test_audience_matcher.py
  test_bot_patterns.py
  test_config_manager.py
  test_evaluator.py
  test_hasher.py
  test_user_context.py
```

## Making Changes

1. Fork the repo and create a branch from `main`.
2. Make your changes. Add or update tests to cover them.
3. Run `pytest` — all tests must pass.
4. Run `ruff check` and `mypy` — no errors.
5. Open a pull request against `main`.

## Releasing

Releases are triggered automatically when `pyproject.toml` is updated on `main`. To cut a release:

1. Bump `version` in `pyproject.toml` (e.g. `1.1.1`).
2. Open a PR with the version bump.
3. Merge — the publish workflow will build and upload to PyPI using OIDC trusted publishing (no token required).

To enable trusted publishing, configure the PyPI project to trust this repository under Settings → Trusted Publishers.

## Coding Conventions

- Python 3.11+. Use type hints everywhere — mypy strict mode is enforced.
- Async-first: all I/O uses `async`/`await` via `httpx`.
- Follow ruff and black formatting (line length 100).
- No additional runtime dependencies beyond `httpx`.

## Reporting Issues

Open an issue on GitHub with a description of the bug or feature request. For security vulnerabilities, email security@signakit.com instead of opening a public issue.
