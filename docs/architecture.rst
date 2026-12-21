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

Import/export workflow
----------------------

The desktop menu model in :mod:`astrologymod.appmenu` registers stable
``Gio.SimpleAction`` names such as ``import-xml``, ``export-png``, and
``import-zet8``. ``astrology_app.menu_actions`` maps those action names to the
legacy handler keys consumed by :class:`astrology_app.ui.main_window.AstrologyMainWindow`.

Single-chart import/export is centered on
:class:`astrology_app.chart.AstrologyInstance`:

- ``exportOAC()`` writes the native ``.yac`` XML format with the active chart's
  timestamp, coordinates, timezone fields, location metadata, and escaped text
  values.
- ``importOAC()``, ``importOroboros()``, ``importSkylendar()``, and
  ``importAstrolog32()`` read one parsed chart record, normalize local time to
  UTC, refresh timezone/geonames metadata where possible, and redraw the active
  chart.
- ``astrologymod.importfile`` contains the external parsers. XML-backed formats
  flow through ``astrologymod.xml_io.parse_xml_file()``, which limits files to
  10 MiB before handing them to ``xml.dom.minidom``.

Rendered chart export always regenerates the current SVG first by calling
``AstrologyInstance.makeSVG()``. SVG export copies that generated file. PNG and
JPEG export render it through librsvg/Cairo in ``astrology_app.export_image``;
ImageMagick is retained only as an opt-in fallback via
``ASTROLOGY_ALLOW_IMAGEMAGICK``. PDF export uses ``Gtk.PrintOperation`` with the
print-sized SVG path from ``makeSVG(printing=...)``. Table views use
``astrology_app.ui.chart_table_io.write_table_svg()`` to fill the shared table
template before printing or exporting a PDF.

Database portability is separate from chart-file import. ``Extra -> Export
Database`` copies the user's ``peopledb`` SQLite file. ``Extra -> Import
Database`` backs up the current file as ``.bak`` and calls
``AstrologySqlite.databaseMerge()``, which validates that the source database
has an ``event_natal`` table with the required columns and preserves duplicates
by adding numbered suffixes to names.

Configuration
-------------

Runtime settings and chart databases live in the user config directory
(``astrologymod.paths.user_data_dir``), backed by SQLite.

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
