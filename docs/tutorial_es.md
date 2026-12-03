# Tutorial: obtener la geometría WKT de una zona de estudio

Este tutorial muestra, paso a paso, cómo delimitar una zona de estudio con **spatial_coord** y
usar el resultado en R, Python o PostGIS. Tiempo estimado: 5 minutos.

App: <https://ajpelu.github.io/spatial_coord/?lang=es>

## 1. ¿Qué es WKT y para qué sirve?

**WKT** (*Well-Known Text*) es una forma estándar de escribir geometrías como texto. Por ejemplo,
un punto en Granada se escribe:

```
POINT (-3.6 37.18)
```

Es el formato que piden muchos formularios de metadatos y repositorios de datos (p. ej., la
cobertura geográfica de un *data paper*), y el que entienden directamente PostGIS, el paquete
`sf` de R, `shapely` en Python o QGIS. Al ser texto, se puede copiar en una hoja de cálculo, un
correo o un script sin necesidad de archivos *shapefile*.

Tres reglas básicas:

| Regla | Detalle |
|---|---|
| Orden de coordenadas | `longitud latitud` (x y). ¡No al revés! |
| Sistema de referencia | Grados decimales WGS84 (EPSG:4326). El WKT no lo incluye: hay que declararlo al leerlo. |
| Polígonos | El primer y el último vértice son el mismo (el polígono está cerrado). |

## 2. Primer contacto con la app

Al abrir la app por primera vez aparece un **tutorial guiado** que recorre cada parte de la
interfaz. Puedes repetirlo cuando quieras con el botón **Tutorial**. El botón **¿Qué es WKT?**
abre una introducción con ejemplos.

La pantalla tiene tres zonas:

1. **Mapa**, con los controles de zoom y las herramientas de dibujo (arriba a la izquierda), el
   selector de mapa base (arriba a la derecha) y las coordenadas del cursor (abajo a la izquierda).
2. **Opciones de salida**: formato (WKT/GeoJSON), número de decimales y la casilla *Acumular*.
3. **Resultado** y botones para copiar, descargar o borrar.

## 3. Ejemplo: delimitar una parcela

1. **Localiza la zona.** Haz zoom hasta tu zona de estudio. Para España, el mapa base
   **PNOA ortofoto (IGN)** permite reconocer bien la vegetación y los caminos.
2. **Elige la herramienta.** Pulsa el icono de **polígono** (o de **rectángulo** para una
   parcela rectangular).
3. **Dibuja.** Haz clic en cada vértice. Para cerrar el polígono, haz clic de nuevo en el primer
   vértice. Si te equivocas, *Borrar último punto* elimina el último vértice.
4. **Revisa el resultado.** Debajo del mapa aparecerá algo como:

   ```
   POLYGON ((-3.395 37.093, -3.389 37.093, -3.389 37.098, -3.395 37.098, -3.395 37.093))
   ```

5. **Ajusta la precisión.** Con 6 decimales la precisión es de unos 0,1 m; para la mayoría de
   usos ecológicos bastan 5 (≈ 1 m) o incluso 4 (≈ 10 m).
6. **Copia o descarga.** *Copiar* lo lleva al portapapeles; *Descargar* guarda
   `geometry.wkt` (o `geometry.geojson`).

### Corregir la geometría

Con el icono de **editar** (lápiz) puedes arrastrar los vértices; confirma con *Guardar*. Con el
icono de **papelera** puedes eliminar una geometría concreta. *Borrar geometrías* lo elimina todo.

## 4. Varias geometrías a la vez

Por defecto, cada nueva geometría sustituye a la anterior. Si marcas
**Acumular geometrías (multi)**, se combinan en una sola:

| Dibujas | Resultado |
|---|---|
| varios puntos | `MULTIPOINT ((-3.39 37.09), (-3.38 37.10))` |
| varias líneas | `MULTILINESTRING ((…), (…))` |
| varios polígonos | `MULTIPOLYGON (((…)), ((…)))` |
| tipos mezclados | `GEOMETRYCOLLECTION (POINT (…), POLYGON ((…)))` |

Es útil, por ejemplo, para describir todas las parcelas de un muestreo en un único campo.

## 5. Usar el resultado

**R (sf)**

```r
library(sf)
parcela <- st_as_sfc(
  "POLYGON ((-3.395 37.093, -3.389 37.093, -3.389 37.098, -3.395 37.098, -3.395 37.093))",
  crs = 4326
)
st_area(parcela)                      # superficie en m²
parcela_utm <- st_transform(parcela, 25830)   # ETRS89 / UTM 30N
```

**R, varias geometrías en una tabla**

```r
sitios <- data.frame(
  id  = c("A", "B"),
  wkt = c("POINT (-3.39 37.09)", "POINT (-3.38 37.10)")
)
sitios_sf <- st_as_sf(sitios, wkt = "wkt", crs = 4326)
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
INSERT INTO parcelas (id, geom)
VALUES ('A', ST_GeomFromText('POINT (-3.39 37.09)', 4326));
```

**QGIS**: instala el complemento *QuickWKT* y pega el texto, o importa un CSV que tenga una
columna WKT (*Capa ▸ Añadir capa ▸ Añadir capa de texto delimitado*, opción *Well known text*).

## 6. Problemas frecuentes

| Problema | Solución |
|---|---|
| Un punto de España aparece en el este de África (Kenia, Tanzania) | Has invertido el orden: WKT es `longitud latitud`. |
| R o PostGIS no saben en qué sistema está la geometría | Indica `crs = 4326` / SRID `4326` al leer el WKT. |
| No se ve el mapa PNOA/IGN | Estas capas sólo cubren España. Cambia a otro mapa base fuera de España. |
| Quiero un círculo | WKT no tiene círculos; dibuja un punto y crea el *buffer* después (`st_buffer()` en R). |
