Architecture
============

Overview
--------

YoUniverse Astrology is a GTK 4 desktop application with an optional FastAPI
backend. Runtime code is split across three Python packages:

``astrology_app``
  Application shell, chart state, SQLite databases, SVG generation, and the main window.

``astrologymod``
  Shared libraries: Swiss Ephemeris wrapper, timezone helpers, geonames lookup,
  chart file import, essential dignities, and GTK compatibility shims.

``astrology_api``
  Optional HTTP backend that exposes chart computation, settings, saved charts,
  and offline geonames search to trusted local clients.

Data flow
---------

1. **User input** (date, time, place) enters :class:`astrology_app.chart.AstrologyInstance`
   from the GTK window or arrives as Pydantic models in ``astrology_api.schemas``.
2. **Ephemeris** positions are computed by :class:`astrologymod.swiss.ephData` via ``pysweph``.
3. **Aspects** and chart metadata are derived in ``chart.py`` or converted to
   JSON by ``astrology_api.services.ephemeris_service``.
4. **SVG** wheel/table files are rendered from XML templates and displayed in GTK
   or returned by the HTTP API.

Configuration
-------------

Runtime settings and chart databases live in the user config directory
(``astrologymod.paths.user_data_dir``), backed by SQLite.

SQLite persistence
------------------

``astrology_app.config.AstrologyCfg`` creates the per-user data directory at
``~/.config/com.youniverse.astrology/`` and resolves both writable user files
and read-only packaged assets. The writable files are:

.. list-table::
   :header-rows: 1

   * - Path
     - Owner
     - Purpose
   * - ``astrodb.sql``
     - ``astrology_app.db.AstrologySqlite``
     - Application settings: ``astrocfg`` keys, house and planet visibility,
       aspect definitions, colors, labels, and recent chart history.
   * - ``peopledb.sql``
     - ``AstrologySqlite`` and ``astrology_api.services.db_service``
     - Saved natal/event charts shown in the desktop database dialog and
       exposed through ``/api/charts/saved``.
   * - ``tmp/*.svg``
     - ``AstrologyInstance.makeSVG()``
     - Last rendered chart/table SVG files used by the GTK view and exports.
   * - ``swiss_ephemeris/``
     - Swiss Ephemeris lookup helpers
     - Optional local ``.se1`` override directory checked before packaged
       ephemeris data.

Packaged SQLite files such as ``geonames.sql`` and ``famous.sql`` are resolved
from the installed data directory and treated as bundled lookup data. The
offline geonames search routes and location dialogs query these files, while
saved charts are written only to ``peopledb.sql``.

Schema lifecycle and runbook
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``AstrologySqlite`` opens ``astrodb.sql`` and ``peopledb.sql`` on construction,
creates missing tables, and commits any schema/default changes before closing
its startup connections. A version mismatch in ``astrocfg`` enables the same
schema check path used by the explicit maintenance flag.

Useful operational commands:

.. code-block:: bash

   astrology --dbcheck  # add missing tables/columns and seed missing defaults
   astrology --purge    # replace default settings tables; keep saved charts

Use ``--dbcheck`` after adding columns to existing tables or adding default
``astrocfg`` keys. Use ``--purge`` only when intentionally resetting default
settings, colors, labels, aspects, or planet visibility; it uses SQLite
``INSERT OR REPLACE`` for defaults and does not delete rows from
``peopledb.sql``.

The desktop database import path validates that an imported file contains the
expected ``event_natal`` schema, copies ``peopledb.sql`` to
``peopledb.sql.bak``, then merges rows by appending `` (#N)`` suffixes to
duplicate names. Export is a direct copy of ``peopledb.sql`` selected through
the file chooser.

Developer constraints
~~~~~~~~~~~~~~~~~~~~~

- Tests and one-off scripts should isolate ``HOME`` before constructing
  ``AstrologyCfg`` or ``AstrologySqlite`` so they do not touch a developer's
  real ``~/.config/com.youniverse.astrology/`` files.
- API handlers run through ``astrology_api.bootstrap.api_context()``, which
  serializes requests with a process-wide lock and binds thread-local
  ``AstrologyCfg``, ``AstrologySqlite``, and ``AstrologyInstance`` objects to
  the legacy module globals.
- ``PATCH /api/settings/astrocfg`` writes raw string keys through
  ``AstrologySqlite.setAstrocfg()``. Add validation at the API boundary before
  exposing new public settings to untrusted clients.

Bundled assets
--------------

Packaged under ``share/astrology/`` at install time:

- ``data/geonames.sql``, ``data/famous.sql``
- ``locale/*/LC_MESSAGES/astrology.mo``
- ``swisseph/*.se1`` ephemeris files
- SVG/XML chart templates and aspect icons

Extension points
----------------

- **Import formats:** ``astrologymod.importfile``
- **House/planet settings:** SQLite tables via ``astrology_app.db``
- **Branding:** ``astrologymod.branding`` (app id, homepage, config dir name)

Diagrams
--------

For **Mermaid** component, sequence, and class diagrams, see ``ARCHITECTURE.md`` in the
repository root (renders on GitHub). A publishing checklist lives in ``PUBLISHING.md``.
Third-party licenses are summarized in ``THIRD_PARTY_NOTICES.md``.
