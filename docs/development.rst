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

GitHub Actions are split by responsibility so pull requests can fail close to
the subsystem that needs attention:

.. list-table::
   :header-rows: 1

   * - Workflow
     - Trigger
     - What it verifies
   * - ``tests.yml``
     - Pushes and pull requests for ``main``/``master``, ``v*`` tags, manual runs
     - Ruff over ``tests`` and ``scripts``, then a Linux full suite plus macOS
       and Windows smoke suites.
   * - ``docs.yml``
     - Pushes and pull requests for ``main``/``master``, manual runs
     - Screenshot presence via ``scripts/verify-screenshots.sh`` and Sphinx HTML
       generation via ``scripts/build-docs.sh``.
   * - ``codeql.yml``
     - Pushes and pull requests for ``main``/``master``, weekly schedule
     - Python CodeQL analysis with read-only repository permissions and
       ``security-events: write`` for upload.
   * - ``verify-release.yml``
     - ``v*`` tag pushes
     - The release tag is annotated, signed, and verifiable by the public key in
       ``.github/gpg/release-signing.asc``.
   * - ``packages.yml``
     - ``v*`` tag pushes, manual runs
     - Debian, RPM, macOS, and Windows package builds. Tag runs also create or
       update the GitHub Release assets.

Useful local parity commands:

.. code-block:: bash

   make dev-check       # lint + unit tests for a quick pre-push gate
   make test-ci         # full Linux CI suite; needs GTK, librsvg, and Xvfb
   make test-screenshots
   make docs            # requires ./install.sh-created .venv first

Operational constraints and common pitfalls:

- The Linux CI suite runs ``./install.sh`` before ``make test-ci`` so the
  virtual environment can see system GTK/PyGObject packages.
- macOS and Windows jobs are smoke checks. They run unit and release tests after
  installing native GTK bindings with Homebrew or MSYS2 UCRT64.
- On MSYS2 UCRT64, ``scripts/install-test-deps.sh`` expects the API stack from
  pacman and skips pip installation for ``requirements-api.txt``.
- Documentation CI does not regenerate screenshots; update them locally with
  ``make update-screenshots`` when UI changes affect ``docs/screenshots/``.
- Package and release details, including signed tag requirements and expected
  artifacts, live in ``PUBLISHING.md``.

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
