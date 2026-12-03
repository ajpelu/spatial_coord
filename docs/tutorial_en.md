# Tutorial: get the WKT geometry of a study area

This tutorial shows, step by step, how to outline a study area with **spatial_coord** and use the
result in R, Python or PostGIS. Estimated time: 5 minutes.

App: <https://ajpelu.github.io/spatial_coord/?lang=en>

## 1. What is WKT and why use it?

**WKT** (*Well-Known Text*) is a standard way of writing geometries as text. For example, a point
in Granada (Spain) is written:

```
POINT (-3.6 37.18)
```

It is the format requested by many metadata forms and data repositories (e.g. the geographic
coverage of a data paper), and it is read directly by PostGIS, the R package `sf`, Python's
`shapely` and QGIS. Because it is plain text, it can be pasted into a spreadsheet, an e-mail or
a script without exchanging shapefiles.

Three basic rules:

| Rule | Detail |
|---|---|
| Coordinate order | `longitude latitude` (x y). Not the other way round! |
| Reference system | WGS84 decimal degrees (EPSG:4326). WKT does not store it: declare it when reading. |
| Polygons | The first and last vertices are identical (the polygon is closed). |

## 2. First look at the app

The first time you open the app, a **guided tour** walks you through each part of the interface.
Replay it at any time with the **Tutorial** button. **What is WKT?** opens a short introduction
with examples.

The screen has three areas:

1. **Map**, with zoom controls and drawing tools (top left), the base-map selector (top right) and
   the cursor coordinates (bottom left).
2. **Output options**: format (WKT/GeoJSON), number of decimals and the *Accumulate* checkbox.
3. **Result**, with buttons to copy, download or clear.

## 3. Example: outline a plot

1. **Find the area.** Zoom to your study area. In Spain, the **PNOA orthophoto (IGN)** base map
   makes vegetation and tracks easy to recognise.
2. **Choose the tool.** Click the **polygon** icon (or **rectangle** for a rectangular plot).
3. **Draw.** Click on each vertex. To close the polygon, click the first vertex again. If you make
   a mistake, *Delete last point* removes the last vertex.
4. **Check the result.** Something like this will appear below the map:

   ```
   POLYGON ((-3.395 37.093, -3.389 37.093, -3.389 37.098, -3.395 37.098, -3.395 37.093))
   ```

5. **Set the precision.** Six decimals give roughly 0.1 m precision; for most ecological uses,
   5 (≈ 1 m) or even 4 (≈ 10 m) are enough.
6. **Copy or download.** *Copy* sends it to the clipboard; *Download* saves `geometry.wkt`
   (or `geometry.geojson`).

### Fixing the geometry

With the **edit** icon (pencil) you can drag vertices; confirm with *Save*. With the **bin** icon
you can delete a single feature. *Clear geometries* removes everything.

## 4. Several features at once

By default, each new feature replaces the previous one. If you tick
**Accumulate geometries (multi)**, they are combined into one:

| You draw | Result |
|---|---|
| several points | `MULTIPOINT ((-3.39 37.09), (-3.38 37.10))` |
| several lines | `MULTILINESTRING ((…), (…))` |
| several polygons | `MULTIPOLYGON (((…)), ((…)))` |
| mixed types | `GEOMETRYCOLLECTION (POINT (…), POLYGON ((…)))` |

This is useful, for instance, to describe all the plots of a survey in a single field.

## 5. Using the result

**R (sf)**

```r
library(sf)
plot_geom <- st_as_sfc(
  "POLYGON ((-3.395 37.093, -3.389 37.093, -3.389 37.098, -3.395 37.098, -3.395 37.093))",
  crs = 4326
)
st_area(plot_geom)                          # area in m²
plot_utm <- st_transform(plot_geom, 25830)  # ETRS89 / UTM zone 30N
```

**R, several geometries in a table**

```r
sites <- data.frame(
  id  = c("A", "B"),
  wkt = c("POINT (-3.39 37.09)", "POINT (-3.38 37.10)")
)
sites_sf <- st_as_sf(sites, wkt = "wkt", crs = 4326)
```

**Python**

```python
from shapely import wkt
import geopandas as gpd

g = wkt.loads("POINT (-3.6 37.18)")
gdf = gpd.GeoDataFrame(geometry=[g], crs="EPSG:4326")
```

**PostGIS**

```sql
INSERT INTO plots (id, geom)
VALUES ('A', ST_GeomFromText('POINT (-3.39 37.09)', 4326));
```

**QGIS**: install the *QuickWKT* plugin and paste the text, or import a CSV with a WKT column
(*Layer ▸ Add Layer ▸ Add Delimited Text Layer*, option *Well known text*).

## 6. Troubleshooting

| Problem | Solution |
|---|---|
| A point in Spain lands in East Africa (Kenya, Tanzania) | Coordinates are swapped: WKT is `longitude latitude`. |
| R or PostGIS does not know the reference system | Declare `crs = 4326` / SRID `4326` when reading the WKT. |
| The PNOA/IGN map is blank | These layers only cover Spain. Use another base map elsewhere. |
| I need a circle | WKT has no circles; draw a point and buffer it afterwards (`st_buffer()` in R). |
