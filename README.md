# GEM-15 Terrain Viewer

A framework-free [MapLibre GL JS](https://maplibre.org/) viewer for the
[GEM-15 (Google Elevation Models, 15 m)](https://storage.googleapis.com/climate-and-sustainability/gem-15_v1.1.0/stac/catalog.json)
STAC catalog (**version 1.1.0**, see [Versions](#versions)). DTM/DSM Cloud-Optimized GeoTIFFs are read directly in the browser,
colored with a hypsometric tint (green lowlands, yellow/orange hills, brown mountains,
white peaks) and optionally hillshaded.

[![GEM-15 Terrain Viewer: 3D terrain of Tenerife with hillshade](docs/viewer-3d.png)](https://bertt.github.io/gem15/)

*Viewer with 3D terrain and hillshade. Live: <https://bertt.github.io/gem15/>*

## About the data: how Google made GEM-15

GEM-15 is an experimental near-global elevation dataset at 15 m grid spacing, derived by Google Research from
sub-meter optical **stereo satellite imagery** (acquired through 2024: mainly 30 cm Pléiades Neo, plus
WorldView-2/3/4, GeoEye-1, Pléiades 1A/1B and 1.5 m SPOT).

- **DSM** (surface model): reconstructed from the stereo imagery at 0.5 m native resolution, then aggregated to 15 m
  (mean of the 2.5 m bilinear DSM within each 15 m cell). DSM files carry extra bands with the 5th/50th/95th percentile and the
  standard deviation within the cell.
- **DTM** (bare-earth terrain model): v1.0 was predicted at 1.0 m by a **deep learning model** and aggregated to 15 m; v1.1 uses a\n  multi-sensor 15 m ML model (Sentinel-1, NISAR, GEDI, RGB imagery and v1.0 elevations as inputs).
- Coverage is 60°S–84°N, excluding Russia, China, Mongolia, Greenland and Antarctica. Water, snow/ice, salt pans and
  other low-texture surfaces (and pixels differing >50 m from Copernicus GLO-30) are masked as no-data.

Details: [Earth Engine catalog entry](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1_1)
and the [preprint](https://eartharxiv.org/repository/view/16034/) ([doi:10.31223/X55N75](https://doi.org/10.31223/X55N75)).

## Versions

| Version | Date | Bucket path | Notes |
|---|---|---|---|
| v1.0 | 2026-09-29 (COGs created) | `gem-15/` | First release. [Catalog entry](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1) |
| v1.1 | 2026-12-02 (STAC items updated) | `gem-15_v1.1.0/` | Current version, used by the viewer. [Catalog entry](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1_1) |

### Differences v1.0 → v1.1

Documented by Google (Earth Engine catalog entry):

| Aspect | v1.0 | v1.1 |
|---|---|---|
| DTM model | Deep learning, 1 m prediction aggregated to 15 m | Multi-sensor 15 m ML model: Sentinel-1, NISAR (2025–2026), GEDI L2A (2019–2025), RGB, v1.0 elevations |
| DSM / percentiles | Original | Recomputed with the updated DTM |
| Destriping | – | Along ALOS orbit tracks (Elkhrachy 2026) |
| Vertical datum | EGM96 (EPSG:5773) | EGM2008 (EPSG:3855) |
| Aerial LiDAR DSM RMSE (9 datasets) | 5.03 m | 4.45 m |
| GNSS CORS DSM RMSE (4,071 stations) | 7.10 m | 6.26 m |
| Aerial LiDAR DTM RMSE (9 datasets) | 6.40 m | 2.20 m |
| GEDI DTM RMSE | 5.50 m | 3.31 m |

Observed in the bucket (2026-12-06):

| Aspect | v1.0 | v1.1 |
|---|---|---|
| Cells (1° × 1°) | 13,485 | 13,485 (same coverage) |
| DSM size | 9.38 TiB | 8.51 TiB |
| DTM size | 1.81 TiB | 1.82 TiB |
| STAC layout | `gem-15/stac/gem-15/<group>/<cell>/<cell>.json` | same, under `gem-15_v1.1.0/` |
### Understanding the accuracy metrics (RMSE)

Google validates GEM-15 against reference data that is more accurate than the satellite product: **aerial LiDAR**
(laser scanning from aircraft, 9 datasets, ~100 M pixels), **GEDI** (spaceborne LiDAR) and **GNSS CORS** stations
(4,071 fixed GPS reference stations). For each reference point the difference between GEM-15 and the reference
height is computed, and summarised as:

- **RMSE** (root mean square error): the typical error in metres. Errors are squared before averaging, so large
  outliers (e.g. tall buildings, dense forest) weigh heavily. Lower is better.
- **DRMSE**: RMSE after removing the mean offset (bias), so it shows the random error only.
- **NMAD** (normalized median absolute deviation): a robust spread that ignores outliers.

*DSM* is compared with the surface (including buildings and trees), *DTM* with the bare earth. Example: a DSM RMSE of
4.45 m means GEM-15 surface heights deviate from LiDAR by roughly 4.5 m (root mean square).

**Trend v1.0 → v1.1** (RMSE in m, from the Google catalog entry; Copernicus GLO-30 / FABDEM baselines not shown):

| Surface | Benchmark | v1.0 | v1.1 | Change |
|---|---|---|---|---|
| DSM | Aerial LiDAR (9 datasets) | 5.03 | 4.45 | −12% |
| DSM | GEDI (global) | 10.06 | 10.02 | −0.4% |
| DSM | GNSS CORS 2025 | 7.10 | 6.26 | −12% |
| DTM | Aerial LiDAR (9 datasets) | 6.40 | 2.20 | −66% |
| DTM | GEDI (global) | 5.50 | 3.31 | −40% |

The DSM improves modestly, while the DTM improves strongly: v1.0's DTM was *worse* than the FABDEM baseline
(6.40 m vs 4.22 m on LiDAR), and v1.1 is now clearly better (2.20 m). The same pattern holds for DRMSE and NMAD.
Caveats from Google: GEDI is an *input* of the v1.1 DTM model (so not an independent check), and the model was
trained on US 3DEP data, so the non-US LiDAR benchmarks are geographically out-of-region.
## How it works

- `app.js` registers a custom MapLibre protocol (`gem://`) that renders 256 px raster tiles on demand.
- For each tile it finds the 1x1 degree STAC items (`stac/gem-15/<group>/<cell>/<cell>.json`),
  reads only the needed window/overview of the COG with HTTP range requests
  ([geotiff.js](https://geotiffjs.github.io/)), reprojects from local UTM with
  [proj4js](http://proj4js.org/), samples elevations bilinearly, and applies the color ramp and hillshade.
- Data is only loaded from zoom level 7 and up.
- Click the map to see the elevation (full 15 m resolution) of the selected layer in a popup.
- Libraries are loaded from CDNs; there is no build step and no server component.

## Coverage inspector

`inspector.html` is a standalone page (MapLibre GL JS, no frameworks, no build step) that shows
which 1° × 1° cells have GEM-15 data, at every zoom level.

- On load it lists the STAC folders in the bucket (10° groups, then the cells in each group) through the
  Cloud Storage JSON API and draws every cell as a polygon; cells without data are not drawn.
- Hover highlights a cell; labels appear from zoom 7.
- Click a cell to load its STAC item and show the details (bbox, resolution, UTM EPSG, dates) plus
  download links for the DTM and DSM Cloud-Optimized GeoTIFFs (with file size and dimensions) and the STAC item JSON.
[![Coverage inspector showing 13485 cells on a globe (screenshot, 2026-11-16)](docs/inspector-globe.png)](https://bertt.github.io/gem15/inspector.html)

*Screenshot taken on 2026-11-16. Live: <https://bertt.github.io/gem15/inspector.html>*

**Statistics (v1.1.0, 2026-12-06):** 13,485 cells with GEM-15 data (1° × 1° each), across 297 groups of 10° × 10°.
The count is read live from the bucket, so it may change as data is added.
v1.1 STAC items last updated: 2026-12-02 (v1.0 COGs were created 2026-09-29).
Total size of the COGs:

| | Files | Size |
|---|---|---|
| DSM | 13,485 | 8.51 TiB (≈ 9.4 TB) |
| DTM | 13,485 | 1.82 TiB (≈ 2.0 TB) |
| Total | 26,970 | 10.33 TiB (≈ 11.4 TB) |

- Open it at `/inspector.html` (live: <https://bertt.github.io/gem15/inspector.html>).

## CORS

The public bucket URLs (`storage.googleapis.com/<bucket>/<object>`) send no CORS headers.
The Cloud Storage JSON API media endpoint
(`https://storage.googleapis.com/storage/v1/b/<bucket>/o/<encoded-object>?alt=media`)
serves the same objects with CORS and `Range` support, so the viewer uses that and works
from any origin, including GitHub Pages.

## Run locally

Serve this folder with any static server, e.g. `python -m http.server 8000`,
then open http://localhost:8000.

## GitHub Pages

Enable GitHub Pages for the repository (branch root). The viewer only needs
`index.html`, `app.js` and `style.css`.

## Files

| File | Purpose |
| --- | --- |
| `index.html`, `style.css` | Page, layer controls and legend |
| `app.js` | Tile rendering, color ramp, hillshade, map |
| `inspector.html` | Coverage map of available cells with details and download links |

## Data

GEM-15 © Google, licensed [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

**Vertical datum:** all elevations are *orthometric* heights (above the geoid, roughly mean sea level),
referenced to the **EGM2008 geoid** ([EPSG:3855](https://epsg.io/3855)); v1.0 used EGM96 ([EPSG:5773](https://epsg.io/5773)), not ellipsoidal (WGS84) heights.
Source: the [GEM-15 Earth Engine catalog entry](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1_1).
The elevation shown in the click popup uses this datum.

**Encoding:** the GeoTIFF COGs store elevation as plain **32-bit floating point** (IEEE float32, `SampleFormat=3`)
in metres, with no scale/offset and DEFLATE compression. DSM files have 5 bands: band 1 is the elevation (mean), the other bands are
the 5th/50th/95th percentile and standard deviation. DTM files have a single band (elevation only). No-data is `NaN` (`GDAL_NODATA=nan`).
The viewer reads band 1 only. (The MapLibre `raster-dem` source it generates for hillshade uses Terrarium RGB encoding,
but that is a derived tile, not the COG encoding.)

Pixels without data (NaN) show the ocean color; clicking such a pixel shows "No data".

## Known artifacts

In rugged terrain you may notice an artifact that most likely originates in the GEM-15 data itself,
not in the viewer.

### Grey patches (no data)

Large and small grey areas appear, mostly in steep high-mountain terrain (zoom 11.6 below).

![Grey no-data patches in GEM-15 terrain at zoom 11.6](docs/nodata-patches.png)

**Likely explanation:** these are pixels without data (NaN), drawn grey. Stereo matching fails where
the imagery has no usable texture or correlation, for example snow and ice fields, cloud cover, deep
shadow, or water. The gaps are not filled in the source data, so the viewer shows them as-is.
Clicking such a pixel shows "No data".
