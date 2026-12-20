# Changelog

## 1.0.0 - 2026-12-20

The first release of rust-pytest supports Python 3.15 and newer. The Python package and command are named `rtest`.

### Test discovery and CI

- Discover tests in Rust without importing Python test modules.
- Export test IDs, warnings and errors with `--collect-only --json`.
- Use `--fail-on-empty` to return exit code 5 when discovery finds no tests.

### Test execution

- Run tests with the native runner or pytest.
- Use `--pytest-functions` to let pytest expand parametrized tests at runtime.
- Run parallel pytest workers with isolated caches and a single progress display via `--unified-output`, including support for pytest-sugar.

### Installation

- CPython 3.15 wheels are available for Linux x86-64 and ARM64, macOS ARM64 and Windows x64.
- Source builds require Rust 1.98 or newer and the Ruff submodule.

For the original project's history, see the [upstream rtest changelog](https://github.com/hughhan1/rtest/blob/main/CHANGELOG.md).
