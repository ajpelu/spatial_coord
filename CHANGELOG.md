# Changelog

## [Unreleased]

### Added
- "How to cite" dialog in the app (text and BibTeX with copy buttons, Zenodo DOIs, author ORCID),
  reachable from the header, the footer and the guided tour.

## [1.0.0] - 2026-12-03

### Fixed
- Base maps no longer break: tile layers are defined directly instead of loading
  `leaflet-providers@latest`, whose v4.0.0 requires an API key for CARTO.
- Removed a duplicated `polyline` key in the drawing options.
- Responsive layout (fixed 800 px widths removed).

### Added
- English interface alongside Spanish (`?lang=es` / `?lang=en`), including the drawing tools.
- Dependency-free guided tutorial and an introduction to WKT with R, Python, PostGIS and QGIS examples.
- GeoJSON output, configurable number of decimals and multi-geometry output
  (`MULTIPOINT`, `MULTILINESTRING`, `MULTIPOLYGON`, `GEOMETRYCOLLECTION`).
- Download button, cursor coordinates and scale bar.
- New base maps: OpenStreetMap, Esri light grey, OpenTopoMap, PNOA orthophoto and IGN base map.
- README, tutorials (EN/ES), `CITATION.cff`, `.zenodo.json` and MIT licence.

### Changed
- All libraries are pinned to fixed versions; Intro.js was removed.
