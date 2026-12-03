# spatial_coord

<!-- badges: start -->
[![App](https://img.shields.io/badge/app-online-1B365D)](https://ajpelu.github.io/spatial_coord/)
[![License: MIT](https://img.shields.io/badge/License-MIT-3C8045.svg)](LICENSE)
<!-- After the first Zenodo release, add the DOI badge here, e.g.:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->
<!-- badges: end -->

**spatial_coord** is a lightweight web app to draw spatial features on a map and obtain their
**Well-Known Text** ([WKT](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry))
or **GeoJSON** representation, following the OGC Simple Features standard
([ISO 19125-1:2004](https://www.iso.org/standard/40114.html)).

It is designed for researchers, data managers and students who need to record the location of a
sampling site, plot or study area in a metadata form, a data paper, a database or a script, without
opening a GIS.

👉 **Open the app:** <https://ajpelu.github.io/spatial_coord/>
(Spanish: [`?lang=es`](https://ajpelu.github.io/spatial_coord/?lang=es) ·
English: [`?lang=en`](https://ajpelu.github.io/spatial_coord/?lang=en))

> *En español:* ver la sección [Resumen en español](#resumen-en-español) y el
> [tutorial](docs/tutorial_es.md).

---

## Features

- Draw **points, lines, polygons and rectangles** on an interactive map.
- Get the geometry as **WKT** or **GeoJSON**, with a configurable number of **decimals** (3–8).
- **Accumulate** several features into a single `MULTIPOINT`, `MULTILINESTRING`, `MULTIPOLYGON`
  or `GEOMETRYCOLLECTION`.
- **Edit** vertices or delete individual features after drawing them.
- **Copy** the result to the clipboard or **download** it as `geometry.wkt` / `geometry.geojson`.
- Live **cursor coordinates** and a metric scale bar.
- Several **base maps** that need no API key (see below), including the Spanish PNOA orthophoto
  and IGN base map.
- **Bilingual interface** (Spanish / English), including the drawing tools.
- Built-in **guided tutorial** (shown on the first visit) and an **introduction to WKT** with
  examples for R, Python, PostGIS and QGIS.
- A single static HTML file: no build step, no server, no tracking.

## Quick start

1. Open <https://ajpelu.github.io/spatial_coord/>.
2. Zoom to your study area and, if useful, change the base map (layers icon, top right).
3. Choose a drawing tool (top left) and draw your feature.
4. Copy or download the WKT/GeoJSON shown below the map.

A step-by-step walkthrough is available in [English](docs/tutorial_en.md) and
[Spanish](docs/tutorial_es.md). Inside the app, click **Tutorial** to replay the guided tour or
**What is WKT?** for a short introduction.

## Output

Coordinates are WGS84 geographic coordinates in decimal degrees
([EPSG:4326](https://epsg.io/4326)), in **longitude latitude** (x y) order.

| You draw | Output (WKT) |
|---|---|
| one point | `POINT (-3.6 37.18)` |
| one line | `LINESTRING (-3.6 37.1, -3.5 37.2)` |
| one polygon or rectangle | `POLYGON ((-3.6 37.1, -3.4 37.1, -3.4 37.3, -3.6 37.1))` |
| several points (*Accumulate* on) | `MULTIPOINT ((-3.6 37.1), (-3.5 37.2))` |
| several polygons (*Accumulate* on) | `MULTIPOLYGON (((…)), ((…)))` |
| mixed types (*Accumulate* on) | `GEOMETRYCOLLECTION (POINT (…), POLYGON ((…)))` |

As a rule of thumb, 5 decimals ≈ 1 m and 6 decimals ≈ 0.1 m at mid latitudes.
Circles are not offered because they have no WKT equivalent.

### Using the output

```r
# R
library(sf)
site <- st_as_sfc("POLYGON ((-3.4 37.0, -3.3 37.0, -3.3 37.1, -3.4 37.0))", crs = 4326)
st_area(site)
```

```python
# Python
from shapely import wkt
site = wkt.loads("POINT (-3.6 37.18)")
```

```sql
-- PostGIS
SELECT ST_GeomFromText('POINT (-3.6 37.18)', 4326);
```

## Base maps

| Name | Provider | Notes |
|---|---|---|
| OpenStreetMap | © OpenStreetMap contributors | Default |
| Esri light grey | Esri | Max. zoom 16 |
| Esri satellite | Esri, Maxar, Earthstar Geographics | |
| Esri topographic | Esri | |
| OpenTopoMap | © OpenTopoMap (CC-BY-SA) | Max. zoom 17 |
| PNOA orthophoto | © Instituto Geográfico Nacional (CC BY 4.0) | Spain only |
| IGN base map | © Instituto Geográfico Nacional (CC BY 4.0) | Spain only |

All layers are loaded directly as XYZ/WMTS tiles and require no API key.

> **Note on the previous version:** the earlier version loaded `leaflet-providers@latest`.
> Since leaflet-providers v4.0.0 the CARTO layers require an API key, which broke the default
> `CartoDB.Positron` base map. The app now defines its tile layers directly and pins every
> library version, so upstream releases cannot break it again.

## Run locally

The app is a single static file. Either open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/ajpelu/spatial_coord.git
cd spatial_coord
python3 -m http.server 8000   # then open http://localhost:8000
```

An internet connection is needed for the libraries (CDN) and the map tiles.

## Project structure

```
spatial_coord/
├── index.html        # the whole app (HTML + CSS + JS)
├── docs/
│   ├── tutorial_en.md
│   └── tutorial_es.md
├── CITATION.cff      # citation metadata (GitHub "Cite this repository")
├── .zenodo.json      # metadata for the Zenodo–GitHub integration
├── CHANGELOG.md
├── LICENSE
└── README.md
```

### Adding a language

All interface text lives in the `I18N` object at the top of the script in `index.html`
(`es` and `en`), plus `DRAW_ES` for the Leaflet.draw toolbar. To add a language, copy the `en`
block, translate it, and add a button to `#lang-switch`. The language is chosen from the
`?lang=` URL parameter, then the last choice stored in the browser, then the browser language.

## Built with

- [Leaflet](https://leafletjs.com/) 1.9.4 (BSD-2-Clause)
- [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw) 1.0.4 (MIT)
- Tiles from OpenStreetMap, Esri, OpenTopoMap and the Instituto Geográfico Nacional (Spain)

The guided tour is written in plain JavaScript (no extra dependency).

## Citation

If you use spatial_coord in your work, please cite it. Citation metadata are provided in
[`CITATION.cff`](CITATION.cff); each release is archived in [Zenodo](https://zenodo.org) with a DOI.

> Pérez-Luque, A.J. (2026). *spatial_coord: a web app to draw spatial features and get their
> WKT representation* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

## License

[MIT](LICENSE) © Antonio Jesús Pérez-Luque

---

## Resumen en español

**spatial_coord** es una aplicación web ligera para dibujar elementos espaciales sobre un mapa y
obtener su representación en **WKT** (*Well-Known Text*) o **GeoJSON**, siguiendo el estándar OGC
Simple Features (ISO 19125-1). Está pensada para investigadores, gestores de datos y estudiantes
que necesitan indicar la localización de una parcela, un punto de muestreo o un área de estudio
en un formulario de metadatos, un *data paper*, una base de datos o un script, sin abrir un SIG.

**Abrir la app:** <https://ajpelu.github.io/spatial_coord/?lang=es>

**Qué permite hacer**

- Dibujar puntos, líneas, polígonos y rectángulos, y editarlos o borrarlos.
- Obtener la geometría en WKT o GeoJSON, con el número de decimales que elijas.
- Acumular varias geometrías en un `MULTIPOINT`, `MULTIPOLYGON` o `GEOMETRYCOLLECTION`.
- Copiar el resultado o descargarlo como archivo.
- Elegir entre varios mapas base sin API key, incluidos la ortofoto PNOA y el mapa base del IGN.
- Usar la interfaz en español o en inglés.
- Seguir un tutorial guiado (aparece en la primera visita) y consultar una introducción a WKT con
  ejemplos para R, Python, PostGIS y QGIS.

Las coordenadas se expresan en grados decimales WGS84 (EPSG:4326), en orden **longitud latitud**.
Consulta el [tutorial en español](docs/tutorial_es.md) para un ejemplo completo.
