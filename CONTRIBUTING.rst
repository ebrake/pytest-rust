Contributing to rtest
====================

Thank you for your interest in contributing to rtest! This document provides guidelines for contributors.

Getting Started
---------------

1. Fork the repository on GitHub
2. Clone your fork locally::

    git clone https://github.com/yourusername/pytest-rust.git
    cd pytest-rust

3. Initialize git submodules (required for ruff dependency)::

    git submodule update --init --recursive

4. Install development dependencies::

    uv sync --dev

5. Set up Rust toolchain::

    rustup update stable

Development Workflow
--------------------

1. Create a feature branch::

    git checkout -b feature/your-feature-name

2. Install in development mode::

    uv run maturin develop

3. Run tests to ensure everything works::

    uv run rtest tests/ --runner native -n 1
    cargo test

4. Make your changes following our coding standards

5. Run linting and type checking::

    uv run ruff format python/ tests/
    uv run ruff check python/ tests/
    uv run ty check python/ tests/ scripts/
    cargo fmt
    cargo clippy

6. Commit your changes using conventional commits::

    git commit -m "feat: add new feature description"

7. Push to your fork and create a pull request

Commit Messages
--------------

We use `Conventional Commits <https://www.conventionalcommits.org/>`_ for versioning:

- ``feat: add new feature`` → minor version bump
- ``fix: resolve bug`` → patch version bump  
- ``feat!: breaking change`` → major version bump
- ``docs: update documentation`` → no version bump

Common types: ``feat``, ``fix``, ``docs``, ``style``, ``refactor``, ``test``, ``chore``

Testing
-------

Run the full test suite::

    # Python tests
    uv run rtest tests/ --runner native -n 1
    
    # Rust tests
    cargo test
    
    # Integration tests
    uv run maturin develop
    uv run python -c "import rtest; print('Import successful')"

For maintainers, see the `Release Process`_ section below.

Release Process
---------------

*This section is for maintainers only.*

Update the package version, lockfiles and changelog together. The Python 3.15
wheels workflow runs on main and uploads four platform wheels as artifacts.
After CI passes, create a GitHub release at the tested commit and attach the
wheels from that run. Run ``publish.yml`` manually at the release tag to upload the
verified GitHub release wheels to PyPI via the ``pypi`` environment.

Community
---------

- **Issues**: Report bugs and request features on GitHub
- **Discussions**: Join conversations in GitHub Discussions
- **Security**: Report security issues privately via GitHub Security tab

Code of Conduct
---------------

This project follows the `Contributor Covenant Code of Conduct <https://www.contributor-covenant.org/version/2/1/code_of_conduct/>`_. 
By participating, you agree to uphold this code.

License
-------

By contributing to rtest, you agree that your contributions will be licensed under the MIT License.