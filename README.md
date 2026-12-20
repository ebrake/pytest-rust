# pytest-rust

**pytest-rust** is a modern take on [rtest](https://github.com/hughhan1/rtest)
for Python 3.15+, with a focus on better maintenance. The Python import and
command are named `rtest`. Discover Python tests in Rust, export
test IDs as JSON, and run pytest workers with a single progress display.

Every push to `main` runs the test suite and builds wheels for Linux, macOS,
and Windows. Each wheel gets an installation and import check before release.

[![Python 3.15+](https://img.shields.io/badge/python-3.15%2B-blue)](https://github.com/ebrake/pytest-rust/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Performance

`rtest` discovers tests through static AST analysis without importing test modules. CI measures collection on fixed
Click, Flask, and Pydantic source revisions using a release build, 3 warmups, and 20 measured runs.

The [benchmark job](https://github.com/ebrake/pytest-rust/actions/workflows/ci.yml) publishes timings, collected test IDs,
and raw Hyperfine reports. See [the benchmark guide](scripts/benchmark/README.md) to reproduce a run.

Static discovery and pytest's import-based collection perform different work and can discover different tests.
The benchmark reports collection time only; it does not claim equivalent test coverage, execution speedups,
or performance regressions across different CI machines.

## Quick Start

### Installation

Use a Python 3.15 environment and install the `pytest-rust` distribution.

```bash
uv pip install pytest-rust
rtest --version
```

The [release wheels](https://github.com/ebrake/pytest-rust/releases) target CPython 3.15
on Linux x86-64 and ARM64, Apple Silicon Macs and Windows x64. Use a separate
environment from upstream `rtest` because both distributions provide the same
Python import and command.

Building from source requires Rust 1.98+ and the initialized Ruff submodule (`git submodule update --init`).

### Basic Usage

```bash
# Collect tests (fast AST-based collection)
rtest --collect-only

# Run tests with native runner
rtest --runner native

# Run tests in parallel (4 workers)
rtest --runner native -n 4
```

### Test discovery in CI

```bash
rtest tests/ --collect-only --json --fail-on-empty > collection.json
```

`--json` requires `--collect-only`. Standard output contains one JSON object, even
when a file fails to parse. Check the exit code before using a partial result.

```json
{"nodeids":["tests/test_api.py::test_login"],"warnings":[],"errors":[]}
```

`nodeids` lists selectors in discovery order. With `--pytest-functions`, each
function appears once. Warnings include `file_path`, `line`, `message` and
`cannot_expand_nodeid` (null when no fallback is needed). Errors include
`nodeid` and `message`. JSON replaces the plain-text fallback lines on stdout.
Use `--cannot-expand-report stderr` or a file path for a separate copy.

`--fail-on-empty` works with collection and both runners. It changes an empty
static collection from success to exit code 5. Collection errors still exit
with 1 and missing paths with 4. Later pytest filtering follows pytest's rules.

### Pytest function selection

`rtest --runner pytest --pytest-functions` selects each discovered test
function once and lets pytest expand its parametrizations. Use this mode when
runtime values, custom ID hooks, or pytest's escaping rules prevent static
parameter IDs from matching pytest. Fixtures and marker filtering remain
pytest's responsibility. The mode selects all parameter variants of each
function; explicit parameter selectors and the native runner are rejected.

Large selector lists are passed through temporary pytest argument files, which
remain available until the child process exits.

Pass pytest marker filters through `--env PYTEST_ADDOPTS="-m critical"`.
Workers with no matching tests do not fail a run when another worker selected
tests; a globally empty selection retains pytest's exit code 5.

Parallel pytest workers use separate temporary cache directories. Pytest's
`cache` fixture remains available within each worker; cached values do not
persist between parallel rtest invocations.
Workers inherit stdout and stderr and use unbuffered Python output, so pytest
progress and failures appear during execution. Worker startup messages identify
the assigned selector counts; concurrent sessions can interleave their output.

`--unified-output` combines parallel pytest results into one live pytest terminal
reporter, with one collection count and final summary. Workers send serialized
reports instead of printing separate session headers. Failures, captured output,
warnings, skips, expected failures, and durations retain pytest's reporting.
The reporter does not collect or execute tests itself. Uncaptured `-s` output
still streams directly, and results appear as parallel tests finish.
Workers also report entry into setup, call, and teardown before those phases
finish. During quiet periods the reporter prints active worker counts and the
longest-running phase every five seconds, including while other workers collect.
Report files are tailed incrementally with bounded reads per worker so a large
backlog cannot prevent another worker's activity from being displayed.
The parent preserves pytest plugin autoload, including Sugar on interactive
terminals. Only worker terminals are suppressed. Caller-supplied plugin exclusions
such as `-p no:sugar` remain authoritative.

`--quiet-collection` suppresses the static selector listing and parameter
expansion warnings when embedding rtest in another CLI. Collection errors are
still reported.

### Native Runner

The native runner (`--runner native`) executes tests using rtest's own decorators:

```python
import rtest

@rtest.mark.cases("value", [1, 2, 3])
def test_example(value):
    assert value > 0

@rtest.mark.skip(reason="Not implemented yet")
def test_skipped():
    pass
```

The native runner respects `python_files`, `python_classes`, and `python_functions` patterns from your
`pyproject.toml` under `[tool.pytest.ini_options]`.

For compatibility, `@pytest.mark.parametrize` and `@pytest.mark.skip` decorators are also supported.

## Roadmap

- **Fixtures** - `@rtest.fixture` with function/class/module scopes and dependency resolution
- **conftest.py support** - Fixture discovery across directory hierarchy
- **Distribution modes** - Group tests by module/class, optimized scheduling algorithms
- **Built-in assertions** - `rtest.raises()` and other assertion helpers
- **Additional markers** - `@rtest.mark.xfail`, `@rtest.mark.skipif`
- **Test selection** - `-k` expression filtering, `--last-failed`, `--failed-first`
- **Better error formatting** - Rich diffs, colorized output, traceback filtering
- **Async test support** - Native `async def test_*()` handling
- **Watch mode** - Re-run tests automatically on file changes

## Known Limitations

### Parametrized Test Discovery

`rtest` supports limited **static expansion** of parametrized tests, including simple uses of:

- **Literal values**: numbers, strings, booleans, None, lists/tuples of literals
- **Module-level constants**: `DATA = [1, 2, 3]` then `@cases("x", DATA)`
- **Class constants**: `Config.MAX_SIZE`
- **Enum members**: `Color.RED`
- **Nested class constants**: `Outer.Inner.VALUE`

```python
from enum import Enum
import rtest

class Color(Enum):
    RED = 1
    GREEN = 2

DATA = [1, 2, 3]

@rtest.mark.cases("value", DATA)  # Resolves to [1, 2, 3]
def test_module_constant(value):
    assert value > 0

@rtest.mark.cases("color", [Color.RED, Color.GREEN])  # Resolves enum members
def test_enum_values(color):
    assert color.value in [1, 2]
```

When static expansion fails, `rtest` emits a warning and falls back to the base test name:

```python
@pytest.mark.parametrize("value", get_data())  # Function call
def test_dynamic(value):
    assert value > 0

@pytest.mark.parametrize("value", [x for x in range(3)])  # Comprehension
def test_comprehension(value):
    assert value > 0
```

```plaintext
warning: Cannot statically expand test cases for 'test.py::test_dynamic': argvalues contains function call 'get_data'
warning: Cannot statically expand test cases for 'test.py::test_comprehension': argvalues contains a comprehension
```

In these cases, test execution is still functionally equivalent - pytest automatically runs all parametrized variants
when given the base function name.

### Path Separator Handling

`rtest` uses platform-specific path separators in test nodeids, while `pytest` normalizes all paths to use forward
slashes (`/`) regardless of platform. For example:

**On Windows:**

- pytest shows: `tests/unit/test_example.py::test_function`
- rtest shows: `tests\unit\test_example.py::test_function`

**On Unix/macOS:**

- Both show: `tests/unit/test_example.py::test_function`

This difference is intentional as `rtest` preserves the native path format of the operating system.

### Native Runner Scope

The native runner (`--runner native`) does not currently support pytest fixtures or `conftest.py` discovery. Projects
that rely on fixtures should use `--runner pytest` instead. Fixture support is tracked in
[#105](https://github.com/hughhan1/rtest/issues/105).

### pytest-xdist Serialization with Decimal Objects

When using `--runner pytest -n N` (parallel pytest execution), projects that use `Decimal` objects in parametrized test
data may fail with a serialization error:

```plaintext
execnet.gateway_base.DumpError: can't serialize <class 'decimal.Decimal'>
```

This is a limitation of pytest-xdist's inter-process communication, which cannot serialize certain Python types. Tests
pass when run without parallelization (`--runner pytest` without `-n`). See
[#116](https://github.com/hughhan1/rtest/issues/116) for details.

### Collection Failures on Complex Codebases

Some projects with complex runtime behavior (e.g., extensive use of plugins, dynamic imports, or metaclass-heavy
patterns) may fail during `rtest` collection despite working correctly with `pytest`. For example, the
[pydantic](https://github.com/pydantic/pydantic) repository encounters errors when collected by `rtest`. See
[#55](https://github.com/hughhan1/rtest/issues/55) for details.

## Contributing

We welcome contributions! See [Contributing Guide](CONTRIBUTING.rst).

## License

MIT - see [LICENSE](LICENSE) file for details.

---

## Acknowledgments

This project takes inspiration from [Astral](https://astral.sh) and leverages crates from [`ruff`].
