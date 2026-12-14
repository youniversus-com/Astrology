Development
===========

Environment setup
-----------------

.. code-block:: bash

   ./install.sh
   source .venv/bin/activate
   pip install -r requirements-dev.txt

Dependency files and checks
---------------------------

The project keeps Python dependency sets small and layered so desktop, API,
test, documentation, and package-build workflows can be updated independently.
GTK 4, PyGObject, and librsvg are intentionally installed by the operating
system; ``./install.sh`` creates ``.venv`` with ``--system-site-packages`` so
those bindings remain importable from the virtual environment.

.. list-table::
   :header-rows: 1

   * - File
     - Used by
     - Purpose
   * - ``requirements.txt``
     - ``./install.sh``, platform CI setup
     - Base Python packages for the desktop install. This file is intentionally
       minimal because GTK and PyGObject come from system packages.
   * - ``requirements-api.txt``
     - ``make api``, ``scripts/run-api.sh``, non-Windows test setup
     - Optional FastAPI backend runtime stack. ``make api`` installs it, then
       reinstalls ``./src`` before starting ``python -m astrology_api``.
   * - ``requirements-test.txt``
     - ``scripts/install-test-deps.sh``, unit and GUI test runners
     - Pytest, property-test, timeout, and benchmark dependencies.
   * - ``requirements-dev.txt``
     - ``make lint``, ``make dev-check``, ``make test-ci``, ``make docs``
     - Developer toolchain: test and API deps plus Ruff, Pyright, mypy, and
       Sphinx.
   * - ``requirements-packaging.txt``
     - Windows/macOS PyInstaller bundle work on the target OS
     - Optional native desktop bundle tooling; Linux packaging uses distro
       build tools instead.

When changing dependency bounds, update the file consumed by the relevant
script and check related package metadata under ``src/pyproject.toml``. The
install and test scripts are the source of truth for local and CI workflows.

Common pitfalls:

- ``make docs`` and ``make api`` require an existing ``.venv``; run
  ``./install.sh`` first.
- If ``gi`` or ``Gtk`` imports fail after installing system packages, deactivate
  any active virtual environment and rerun ``./install.sh`` so
  ``include-system-site-packages`` is enabled.
- On MSYS2 UCRT64, ``scripts/install-test-deps.sh`` skips pip installation of
  the API stack because packages such as Pydantic and FastAPI are supplied by
  pacman in CI.

Daily commands
--------------

.. list-table::
   :header-rows: 1

   * - Command
     - Description
   * - ``make run``
     - Reinstall app and launch ``astrology``
   * - ``make api``
     - Install API extras and launch the optional FastAPI backend
   * - ``make dev-check``
     - Lint + unit tests (fast gate)
   * - ``make test-ci``
     - Full CI suite
   * - ``make docs``
     - Build Sphinx HTML under ``docs/_build/html/``
   * - ``make update-screenshots``
     - Regenerate PNGs under ``docs/screenshots/`` (headless GTK + Xvfb)
   * - ``make test-screenshots``
     - Verify committed documentation PNGs exist
   * - ``make package-deb``
     - Build Debian package

Documentation screenshots
-------------------------

User-interface PNGs for the README and this manual live in ``docs/screenshots/``.
They are captured headlessly from fixed chart data (same as golden tests).

.. code-block:: bash

   make update-ephemeris    # if src/swisseph/*.se1 are missing
   make update-screenshots  # regenerate all PNGs
   make test-screenshots    # CI gate: PNGs must exist

Requires Xvfb on Linux (``sudo apt install xvfb``). See ``docs/screenshots/README.md``.

Tests
-----

Markers are defined in ``pytest.ini``:

- ``unit`` — logic without GTK window
- ``gui`` — headless GTK (needs Xvfb)
- ``golden`` — SVG snapshot regression
- ``release`` — install smoke checks

.. code-block:: bash

   make test-unit
   make test-gui
   make test-all

Continuous integration
----------------------

GitHub Actions workflows under ``.github/workflows/`` are thin wrappers around
the same scripts used locally. When a workflow changes, update the matching
``Makefile`` target or script documentation so maintainers can reproduce the
failure without guessing at hosted-runner setup.

.. list-table::
   :header-rows: 1

   * - Workflow
     - Triggers
     - What it checks
     - Local parity
   * - ``tests.yml``
     - Pushes and pull requests to ``main``/``master``, ``v*`` tags, manual runs
     - Ruff linting, Linux full tests, macOS unit/release smoke tests, and
       Windows MSYS2 unit/release smoke tests
     - ``make dev-check`` for the fast gate; ``make test-ci`` for the full
       Linux suite
   * - ``docs.yml``
     - Pushes and pull requests to ``main``/``master``, manual runs
     - Screenshot presence plus Sphinx HTML generation
     - ``make test-screenshots`` and ``make docs``
   * - ``codeql.yml``
     - Pushes and pull requests to ``main``/``master``, weekly schedule
     - GitHub CodeQL Python analysis with the local model pack
     - No exact local equivalent; inspect ``.github/codeql/`` when changing
       modeled sources or sinks
   * - ``verify-release.yml``
     - ``v*`` tag pushes
     - Requires a signed annotated release tag trusted by
       ``.github/gpg/release-signing.asc``
     - ``git tag -v vX.Y.Z`` after importing the release public key
   * - ``packages.yml``
     - Manual runs and ``v*`` tag pushes
     - Debian, RPM, macOS, and Windows package artifacts; tag pushes also create
       or update the GitHub Release assets
     - ``make package-deb`` / ``make package-rpm`` on Linux; run macOS and
       Windows bundle scripts on those target platforms

Operational notes:

- Monthly Dependabot updates cover both Python requirement files and GitHub
  Actions. Action major-version bumps should be reviewed across every workflow
  because checkout, setup-python, and artifact actions are shared by several
  jobs.
- Linux hosted jobs install GTK 4, PyGObject, librsvg, ImageMagick, Xvfb, and
  ``python3-venv`` before invoking project scripts. Local failures to import
  ``gi`` usually mean ``./install.sh`` needs to be rerun after the system
  packages are installed.
- macOS smoke jobs use Homebrew GTK/PyGObject libraries and export
  ``GI_TYPELIB_PATH``, ``DYLD_LIBRARY_PATH``, and ``PYTHONPATH`` before tests.
  Keep local bundle or smoke-test instructions in sync with those environment
  variables.
- Windows smoke jobs run in MSYS2 UCRT64. ``scripts/install-test-deps.sh`` skips
  pip installation of the API stack there because FastAPI and related compiled
  packages are supplied by pacman in CI.
- Package workflows set ``ASTROLOGY_UPDATE_EPHE=1`` before build scripts so the
  Swiss Ephemeris data is present in generated artifacts.

Documentation strings
---------------------

Public modules under ``astrology_app``, ``astrologymod``, and ``astrology_api``
should include:

1. A **module docstring** describing purpose.
2. **Google-style docstrings** on public classes and functions.

Sphinx autodoc picks these up automatically (see :doc:`api/index`).

Type checking
-------------

``pyright`` and ``mypy`` configuration lives in the root ``pyproject.toml``.
GTK bindings are stubbed under ``typings/``.

Contributing
------------

See `CONTRIBUTING.md <https://github.com/YOUR_ORG/astrology/blob/main/CONTRIBUTING.md>`_
in the repository root.
