# Hydrological Analysis Pipeline -- Developer Wiki

Generic pipeline that runs standard hydrology algorithms for a given area of interest.

![Workflow](https://raw.githubusercontent.com/mastershubham/hydro_stack/116ad27cc23bff6677580bc67102f42542c7be3e/images/hydro_stack.svg)

---

## Table of Contents

1. [Background](#background)
2. [Architecture / Pipeline Flow](#architecture--pipeline-flow)
3. [Module: `hydrological_analysis.py`](#module-hydrological_analysispy)
   - [`parse_args()`](#parse_args)
   - [`setup_grass_session()`](#setup_grass_session)
   - [`get_utm_epsg_for_bbox()`](#get_utm_epsg_for_bbox)
   - [`dem_preprocessing()`](#dem_preprocessing)
   - [`natural_depressions()`](#natural_depressions)
   - [`calculate_flow_accumulation()`](#calculate_flow_accumulation)
   - [`merge_small_watersheds()`](#merge_small_watersheds)
   - [`compute_pour_points()`](#compute_pour_points)
   - [`compute_catchment_area()`](#compute_catchment_area)
   - [`compute_mws_connectivity()`](#compute_mws_connectivity)
   - [`compute_catchments_with_stream_order()`](#compute_catchments_with_stream_order)
   - [`export_outputs()`](#export_outputs)
   - [`main()`](#main)
4. [Module: `dem_downloader.py`](#module-dem_downloaderpy)
5. [Deployment: `Dockerfile`](#deployment-dockerfile)
6. [Getting Started](#getting-started)
7. [Conclusion](#conclusion)
8. [License](#license)

---

## Background

### Hydrological Concepts Underpinning the Pipeline

This section summarizes the core geomorphological/hydrological concepts the codebase implements, to give contributors the domain context needed to reason about correctness when modifying pipeline stages.

#### Digital Elevation Model (DEM)
A raster grid where each cell stores a ground elevation value. This pipeline sources DEMs from OpenTopography (`dem_downloader.py`), defaulting to `srtm30` (SRTM GL1, 30m resolution) per `CONFIG["DEM"]` in `hydrological_analysis.py`, though `DEM_REGISTRY` supports six alternative products (Copernicus DSM, NASADEM, ALOS World 3D, SRTM15+ bathymetry) selectable via `dem_key`.

#### DEM Conditioning (Fill / Breach)
Raw DEMs contain spurious local minima ("pits" or "sinks") caused by sensor noise, resolution artifacts, or vegetation/building returns in radar-derived products. Left uncorrected, these pits break flow-routing algorithms by trapping simulated flow before it reaches a real outlet. Two standard remediation strategies exist:
- **Filling** — raises pit-cell elevation to the level of its lowest spill point, guaranteeing monotonic downhill flow at the cost of creating locally flat plateaus.
- **Breaching** — carves a narrow downhill channel through the obstruction instead, preserving more of the original terrain relief but only for individually diagnosable pits.

This pipeline uses **filling exclusively**, implemented via `richdem.FillDepressions` in `dem_preprocessing()`. A commented-out `whitebox_workflows`-based alternative (`fill_pits` + `breach_depressions_least_cost`) exists in source as a documented-but-inactive alternative — see that function's dedicated documentation for tradeoffs.

#### D8 Flow Direction
The pipeline uses the **D8 (deterministic eight-neighbor) flow model**: from each cell, water is routed entirely to whichever one of its eight neighbors has the steepest downhill gradient. This is the industry-standard, computationally simple alternative to multiple-flow-direction (MFD) models, which split flow fractionally across several downhill neighbors. D8 is used throughout this pipeline via GRASS's `r.watershed` (`-s` flag) and `r.stream.extract`.

> ⚠️ **Two independent D8 direction rasters exist in this codebase** with potentially different encodings/edge-case handling: `flow_dir_watershed` (from `r.watershed`) and `flow_dir_st` (from `r.stream.extract`). Functions consuming direction rasters are encoding-specific — see the "Known Risks" sections of `merge_small_watersheds()`, `compute_pour_points()`, `compute_mws_connectivity()` (all expect `r.watershed`'s encoding) versus `compute_catchments_with_stream_order()` (expects `r.stream.extract`'s encoding, via `r.stream.basins`).

#### Flow Accumulation
For each cell, the count (or, when weighted, the total contributing area) of all upstream cells whose D8 flow path passes through it. High-accumulation cells correspond to channels/streams; low-accumulation cells correspond to hillslopes. Computed via `r.watershed`'s `accumulation` output in `calculate_flow_accumulation()`; converted to physical units (m²) in `compute_catchment_area()`.

#### Stream Extraction & Threshold Sensitivity
A **flow-accumulation threshold** determines which cells are classified as "stream" versus "hillslope" — cells exceeding the threshold are considered part of the channel network. This is inherently a modeling choice, not a fixed physical boundary: lower thresholds produce denser, more headwater-inclusive networks; higher thresholds produce only major channels. The pipeline exposes this as the user-facing `--threshold` CLI argument (default 100 cells, consumed by `r.stream.extract`), while a *separate*, internally-fixed threshold (`HYPER_PARAM = 1200`) governs the coarser initial micro-watershed segmentation via `r.watershed`. See `calculate_flow_accumulation()` docs for the distinction between these two thresholds.

#### Strahler & Shreve Stream Order
Classification schemes for ranking stream segments by relative hierarchical position in the network:
- **Strahler order**: headwater streams start at order 1; when two streams of equal order merge, the resulting segment increments by one order (order only increases at confluences of *equal*-order tributaries). Widely used because it correlates loosely with stream size/discharge.
- **Shreve order** (also called *magnitude*): additive rather than ordinal — every confluence sums the orders of its tributaries. More sensitive to total upstream network complexity.

Both are computed via GRASS's `r.stream.order` addon (installed at build time — see the [Dockerfile](#deployment-dockerfile) section), producing `strahler_order` and `shreve_order` rasters. Only Strahler order is currently propagated further downstream (via `compute_catchments_with_stream_order()`); Shreve order is computed but not consumed elsewhere in the pipeline — worth noting as either latent functionality or dead computation depending on intended future use.

#### Watershed / Basin Delineation & Micro-watershed Merging
`r.watershed` produces an initial basin segmentation at fine granularity (governed by `HYPER_PARAM`), typically yielding many watersheds too small to be practically useful. `merge_small_watersheds()` iteratively consolidates any basin below a user-specified minimum area (`--min_watershed_size`, hectares) into a hydrologically appropriate neighbor — preferring the downstream basin, falling back to the largest upstream basin at true outlets — repeating until all basins meet the threshold or no valid merge target remains. See that function's dedicated documentation for the full algorithm, complexity analysis, and known edge-case risks (sentinel-collision, merge-direction implications).

#### Pour Points
The single outlet cell of a basin — the boundary cell through which all of that basin's contributing flow exits, identified as the basin-boundary cell with maximum flow accumulation whose downstream neighbor lies outside the basin (or off-grid). Computed in `compute_pour_points()`, and reused as anchor points for basin-to-basin connectivity graph construction in `compute_mws_connectivity()`.

#### Basin Connectivity Graph
Given each basin's pour point and the D8 direction at that cell, the immediate downstream basin (if any) is identified, yielding a directed edge in a basin-adjacency graph. This is a **single-hop, local** determination (see risk notes in `compute_mws_connectivity()` docs) rather than a full flow-path trace, which is valid under the assumption that a properly-defined pour point's immediate downstream neighbor is itself in a different basin — consistent with how pour points are defined in `compute_pour_points()`.

### Software & Standards This Pipeline Builds On

| Component | Role |
|---|---|
| **GRASS GIS** (`r.watershed`, `r.stream.extract`, `r.stream.order`, `r.stream.basins`, `r.fill.dir`) | Core hydrological raster analysis engine; the pipeline's primary computational backend. |
| **`r.stream.order`, `r.stream.basins`** | Non-default GRASS addons, installed at Docker build time (`r.stream.basins` from a maintainer-controlled fork — see Dockerfile documentation for reproducibility risks). |
| **RichDEM** (`richdem`) | Depression-filling (`FillDepressions`) for DEM conditioning. |
| **Whitebox Workflows** (`whitebox_workflows`) | Independent sink-depth diagnostic (`depth_in_sink`), decoupled from the primary GRASS-based flow-routing chain. |
| **GDAL / rasterio** | Raster I/O, reprojection (`gdalwarp`), and mosaic merging (DEM tile stitching in `dem_downloader.py`). |
| **OpenTopography API** | Source of global DEM products (SRTM, Copernicus DSM, NASADEM, ALOS World 3D, SRTM15+). |
| **GeoPandas / Shapely** (implicit via `gpd`) | Vector boundary handling and CRS reprojection for the input watershed shapefile. |

This mix of tools reflects a deliberate design choice to lean on mature, peer-reviewed, open-source hydrological algorithms (GRASS's `r.watershed`/`r.stream.*` suite in particular has decades of use in the scientific literature) rather than reimplementing flow-routing logic from scratch — with the notable exception of `merge_small_watersheds()`, `compute_pour_points()`, and `compute_mws_connectivity()`, which are custom NumPy-based post-processing layers built on top of GRASS's raw outputs to address watershed-merging and connectivity needs not directly provided by GRASS's built-in modules.

---

## Architecture / Pipeline Flow

The pipeline's entry point is `main()` in `hydrological_analysis.py`, which orchestrates every stage below in strict sequential order:

```
parse_args()
   │
   ▼
Read shapefile → determine UTM zone (get_utm_epsg_for_bbox)
   │
   ▼
Download DEM (dem_downloader.DEMDownloader)
   │
   ▼
setup_grass_session()  →  import + reproject DEM (gdalwarp)
   │
   ▼
dem_preprocessing()  (fill depressions → dem_conditioned.tif)
   │
   ▼
Import DEM + watershed vector into GRASS, apply mask
   │
   ▼
natural_depressions()  (diagnostic only, unconditioned DEM)
   │
   ▼
calculate_flow_accumulation()  →  flow_acc, flow_dir_watershed, micro_watersheds
   │
   ▼
r.stream.extract  →  streams_rast, flow_dir_st
   │
   ▼
r.stream.order  →  strahler_order, shreve_order, streams_with_order
   │
   ▼
compute_catchments_with_stream_order()  →  catchment_stream_order
   │
   ▼
merge_small_watersheds()  →  final micro_watersheds
   │
   ▼
Attribute cleanup (v.db.join / v.db.dropcolumn on streams_with_order)
   │
   ▼
compute_pour_points()  →  pour_points vector + dict
   │
   ▼
compute_catchment_area()  →  catchment_area_m2
   │
   ▼
r.to.vect  →  watersheds_vect
   │
   ▼
compute_mws_connectivity()  →  edges, basin_centroids, basin_ids
   │
   ▼
Populate watersheds_vect attributes (downstream_id, upstream_ids, flow_direction)
   │
   ▼
export_outputs()  →  final GeoTIFF/GeoJSON deliverables
```

**Key cross-cutting notes for contributors:**
- Two independent D8 flow-direction rasters are threaded through this pipeline (`flow_dir_watershed` vs. `flow_dir_st`) — see [Background](#background) for which functions expect which encoding.
- `compute_catchments_with_stream_order()` mutates the GRASS region globally and does not restore it before `merge_small_watersheds()` runs — see that function's risk notes.
- GRASS session/state (region, mask) is shared mutable context across nearly every function in this module; most functions assume a specific region/mask is already active rather than setting it up themselves.

---

## Module: `hydrological_analysis.py`

### `parse_args()`

**Signature:**
```python
def parse_args() -> argparse.Namespace
```

Parses and validates command-line arguments using `argparse`, providing a single source of runtime configuration for the pipeline.

**Returns:** An `argparse.Namespace` with:

| Attribute | Type | Required | Default | Description |
|---|---|---|---|---|
| `shp` | `str` | Yes | — | Path to input shapefile defining the watershed boundary. |
| `output` | `str` | Yes | — | Output directory for all exported rasters, vectors, and plots. |
| `grassdb` | `str` | No | `Path.home() / "grassdata"` | Root directory for the GRASS GIS database/location structure. |
| `threshold` | `int` | No | `100` | Flow-accumulation threshold (cells) for `r.stream.extract`. Lower = denser network. |
| `min_watershed_size` | `int` | No | `MIN_WATERSHED_SIZE` (500) | Minimum micro-watershed size in **hectares**, passed to `merge_small_watersheds()` as `min_area_ha`. |

**Known Risks / Suggested Improvements:**
- Help text for `--min_watershed_size` doesn't explicitly clarify the unit is hectares to CLI users.
- No range/type validation on `--threshold` or `--min_watershed_size` — a `0` or negative value silently propagates downstream into GRASS calls rather than failing with a clear CLI error.
- `--grassdb` default is evaluated at parse time via `Path.home()` — worth knowing if reused in a mockable/test context.
- No validation that `--shp` points to an existing file; failure is deferred to `gpd.read_file()`.

**Downstream consumers:** `args.shp` → `gpd.read_file()`; `args.output` → all file I/O; `args.grassdb` → `setup_grass_session()`; `args.threshold` → `r.stream.extract`; `args.min_watershed_size` → `merge_small_watersheds()`.

---

### `setup_grass_session()`

**Signature:**
```python
def setup_grass_session(grassdb: str, epsg: int, project_name: str = "hydro_project")
```

Initializes a GRASS GIS environment: locates the GRASS binary, exposes GRASS's Python bindings, creates a new GRASS *location* if one doesn't already exist, and opens a session in the `PERMANENT` mapset.

**Parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `grassdb` | `str` | Yes | Root path of the GRASS database directory. |
| `epsg` | `int` | Yes | EPSG code used to create the GRASS location's CRS. |
| `project_name` | `str` | No | GRASS location name. In `main()`, actually passed the output directory's folder name, not the documented default. |

**Returns:** `grass_session.Session` (open, must be closed) if `grass_session` is importable; otherwise `None` (fallback `gsetup.init()` path). Callers must handle both return types.

**Behavior:**
1. Resolves paths, hardcodes `mapset = "PERMANENT"`.
2. Locates `grass` binary via `shutil.which`; hard `sys.exit()` if missing (not catchable).
3. Discovers and prepends GRASS's Python path to `sys.path`.
4. Creates a new GRASS location if `grassdb_path / project_name` doesn't exist (`grass -c EPSG:{epsg} -e`); **skips creation and does not validate CRS if the location already exists.**
5. Opens a session via `grass_session.Session`, falling back to `grass.script.setup.init()`.

**Known Risks / Suggested Improvements:**
- ⚠️ **Silent CRS mismatch**: re-running with a different `epsg` but the same `project_name`/`grassdb` silently reuses the old location's CRS.
- `sys.exit()` inside a reusable function harms testability — consider a custom exception instead.
- No rollback if location creation succeeds but session opening fails.
- Hardcoded `mapset` prevents concurrent runs against the same `grassdb`.
- The two initialization paths (`Session` vs. `gsetup.init`) have different return semantics that leak into caller code.

---

### `get_utm_epsg_for_bbox()`

**Signature:**
```python
def get_utm_epsg_for_bbox(bbox: tuple[float, float, float, float]) -> str
```

Determines the most appropriate UTM EPSG code for a geographic bounding box via `pyproj`'s CRS database.

**Parameters:** `bbox` — `(west, south, east, north)` in decimal degrees (WGS 84).

**Returns:** `str` EPSG code (e.g., `"32643"`) — note this is a **string**, not `int`, despite downstream type hints treating it as `int`.

**Raises:** `ValueError` if no UTM CRS matches the AOI.

**Behavior:** Queries `pyproj.database.query_utm_crs_info` and returns the first candidate's `.code`.

**Known Risks / Suggested Improvements:**
- No validation of `bbox` ordering (`west < east`, `south < north`).
- Ambiguous zone selection when an AOI straddles two UTM zones — only the first candidate is used, with no logging of alternatives.
- Return type inconsistency (`str` vs. `int` type hints elsewhere) — recommend standardizing via `int(utm_info[0].code)`.

**Downstream consumers:** `setup_grass_session()`, `gdalwarp -t_srs`, `watershed_gdf.to_crs(epsg=epsg)`.

---

### `dem_preprocessing()`

**Signature:**
```python
def dem_preprocessing(input_dem: str, output_dir: str | Path) -> richdem.rdarray
```

Hydrologically conditions the input DEM by filling depressions using `richdem`, producing a depression-free surface for downstream flow analysis. This is the **active** implementation; a `whitebox_workflows`-based alternative exists commented out in source.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| `input_dem` | `str` | Path to the UTM-reprojected raw DEM. |
| `output_dir` | `str`/`Path` | Directory for `dem_conditioned.tif`. |

**Returns:** `richdem.rdarray` — **effectively dead code** in `main()`'s current flow, since `main()` re-reads the written GeoTIFF from disk rather than using the returned array.

**Behavior:** Loads DEM via `rd.LoadGDAL(..., no_data=-9999.0)` (hardcoded sentinel), runs `rd.FillDepressions(..., in_place=False)`, saves via `rd.SaveGDAL`.

**Known Risks / Suggested Improvements:**
- ⚠️ **Hardcoded `no_data=-9999.0`** rather than read from the source raster's actual metadata — could silently corrupt real no-data regions if the true sentinel differs.
- Dead return value — `main()` doesn't use it.
- Stray `print(dem_in)` debug statement.
- No error handling around load/save.
- Only performs filling, not breaching (see [Background](#background) for tradeoffs).

**Related:** `natural_depressions()` (separate diagnostic, unconditioned DEM); commented-out `fill_sinks()`/`whitebox`-based `dem_preprocessing()` alternatives.

---

### `natural_depressions()`

**Signature:**
```python
def natural_depressions(input_dem: str, output_dir: str | Path) -> None
```

Computes a diagnostic "sink depth" raster on the **raw, unconditioned** DEM via `whitebox_workflows`, quantifying natural depressions independently of the filling step used for actual flow routing.

**Parameters:** `input_dem` (unconditioned DEM path), `output_dir` (destination for `natural_depressions.tif`).

**Returns:** `None` — side-effect only.

**Behavior:** Instantiates a fresh `WbEnvironment`, computes `depth_in_sink`, writes the result to disk.

**Known Risks / Suggested Improvements:**
- Output is **orphaned from the export pipeline** — not included in `rasters_to_export` (commented out with a dangling reference to an undefined `depressions` variable).
- Returns `None` rather than the output path, limiting programmatic verification.
- Third distinct raster library in the pipeline (alongside `richdem` and GRASS) — increases maintenance surface area.
- No error handling around read/write.

---

### `calculate_flow_accumulation()`

**Signature:**
```python
def calculate_flow_accumulation(dem_filled: str, hyperparam_threshold: int) -> tuple[str, str, str]
```

Thin wrapper around GRASS's `r.watershed`. Computes D8 flow direction, positive flow accumulation, and an initial micro-watershed segmentation in a single call.

**Parameters:**

| Name | Description |
|---|---|
| `dem_filled` | Name of the filled DEM raster already imported into GRASS (e.g. `"dem_conditioned"`). |
| `hyperparam_threshold` | Minimum contributing cell count for basin/stream seeding. In `main()`, this is `HYPER_PARAM = 1200`, **not** the user-facing `args.threshold`. |

**Returns:** Fixed, hardcoded raster names: `("flow_acc", "flow_dir_watershed", "micro_watersheds")`.

**Behavior:** Single `r.watershed` call with `flags="as"` (`-a` positive accumulation, `-s` single-flow D8). The `stream=` output parameter is commented out — stream extraction happens separately via `r.stream.extract`.

**Known Risks / Suggested Improvements:**
- Hardcoded output names prevent safe reuse/parallel invocation.
- Two competing "threshold" concepts (`HYPER_PARAM` vs. `args.threshold`) sharing similar naming — worth renaming for clarity.
- Produces `flow_dir_watershed`, a **distinct encoding** from `r.stream.extract`'s `flow_dir_st` — see [Background](#background).
- No validation that `dem_filled` exists before calling `r.watershed`.

**Downstream consumers:** `flow_acc` → `r.stream.extract`, `merge_small_watersheds`, `compute_pour_points`, `compute_catchment_area`. `flow_dir_watershed` → `merge_small_watersheds`, `compute_pour_points`, `compute_mws_connectivity`, final export. `micro_watersheds` → reassigned by `merge_small_watersheds()`.

---

### `merge_small_watersheds()`

**Signature:**
```python
def merge_small_watersheds(
    micro_watersheds_rast: str,
    flow_acc_rast: str,
    flow_dir_rast: str,
    min_area_ha: float,
    epsg: int,
    output_rast: str = "micro_watersheds",
) -> str
```

Iteratively merges basins smaller than `min_area_ha` into a hydrologically appropriate neighbor (preferentially downstream, falling back to the largest upstream basin) until all basins meet the minimum size or no further merge is possible. A **vectorized reimplementation** of an original per-cell-loop algorithm — merge *logic* unchanged, topology construction reduced from O(n·b) to O(n).

**Parameters:**

| Name | Description |
|---|---|
| `micro_watersheds_rast` | Initial basin segmentation raster (from `r.watershed`). |
| `flow_acc_rast` | Flow accumulation raster (identifies pour points). |
| `flow_dir_rast` | D8 direction raster — **must use `r.watershed`'s encoding**. |
| `min_area_ha` | Minimum acceptable basin size, hectares. |
| `epsg` | EPSG for the temporary GeoTIFF re-import step. |
| `output_rast` | Output raster name (default overwrites input name). |

**Returns:** `str` — echoes `output_rast`.

**Algorithm summary:**
1. Computes `min_cells` from region resolution.
2. Loads basin/accumulation/direction arrays into NumPy.
3. `_build_maps_vectorized()` computes `area_cells`, `downstream`, `upstream` per basin in one vectorized pass (candidate pour-point masking + `np.lexsort` argmax-per-group).
4. Iterative merge loop: smallest-first, merges into downstream basin (preferred) or largest upstream basin (fallback); patches topology dicts in-place per pass; terminates when a pass produces zero merges.
5. Renumbers basins to a compact sequential range via a sign-flip trick.
6. Exports via temporary GeoTIFF + `r.in.gdal` re-import.

**Complexity:** `O(k · (n + b log b))` where `k` ≤ basin count.

**Known Risks / Suggested Improvements:**
- ⚠️ Full topology rebuild every iteration is the dominant cost — an incremental update could reduce this further.
- ⚠️ **Renumbering sentinel collision risk**: if final basin count reaches exactly `9999`, its negated ID collides with the nodata-reset check (`basin_arr[basin_arr == 9999] = -9999`) — latent correctness bug at scale.
- Vestigial `!= 9999` filter in the final count log line.
- Merges can go "upstream" when no downstream target exists — intentional but worth flagging for hydrological QA.
- No validation that `flow_dir_rast` uses the correct encoding.
- `int8` cast for direction values assumes `r.watershed`'s 1–8 range.

**Downstream consumers:** `compute_pour_points()`, `compute_mws_connectivity()`, `r.to.vect` → `watersheds_vect`, final export.

---

### `compute_pour_points()`

**Signature:**
```python
def compute_pour_points(
    micro_watersheds_rast: str,
    flow_acc_rast: str,
    flow_dir_rast: str,
    output_vector: str = "pour_points",
) -> tuple[str, dict]
```

For each basin, identifies the true outlet cell (pour point) — the boundary cell where flow exits the basin with the highest flow accumulation — and writes all pour points as a GRASS point vector.

**Parameters:** `micro_watersheds_rast` (merged basins), `flow_acc_rast`, `flow_dir_rast` (**must be `r.watershed`'s encoding**), `output_vector`.

**Returns:** `(output_vector: str, pour_pts: dict[int, tuple[int, int]])` — basin ID → `(row, col)` pour-point index.

**Behavior:** For each basin, iterates every member cell in a **Python-level loop**, identifying candidate boundary/exit cells and keeping the one with maximum accumulation; falls back to the global-max-accumulation cell if no candidate is found.

**Known Risks / Suggested Improvements:**
- ⚠️ **Performance**: pure Python per-cell loop, unlike the vectorized approach used in `merge_small_watersheds` — the strongest candidate for the same vectorization treatment.
- ⚠️ **Orphaned raster** (`micro_watersheds_int`) — never cleaned up via `g.remove`, unlike the equivalent in `merge_small_watersheds`.
- Undefined tie-breaking behavior for equal accumulation values.
- Fallback path can silently select an interior high-accumulation cell rather than a true boundary outlet.

**Downstream consumers:** `output_vector` → final export. `pour_pts` → `compute_mws_connectivity()`.

---

### `compute_catchment_area()`

**Signature:**
```python
def compute_catchment_area(
    flow_acc_rast: str,
    dem_rast: str,
    output_rast: str = "catchment_area_m2",
) -> str
```

Converts flow accumulation (cell counts) into physical contributing area (m²) by multiplying by per-cell area.

**Parameters:** `flow_acc_rast`, `dem_rast` (**accepted but unused**), `output_rast`.

**Returns:** `str` — echoes `output_rast`.

**Behavior:** `r.mapcalc` scalar multiplication (`accumulation × cell_area`); sets `units="m2"` metadata via `r.support`.

**Known Risks / Suggested Improvements:**
- ⚠️ **Unused `dem_rast` parameter** — vestigial or unnecessary; recommend removing or documenting why it's retained.
- Assumes a projected (meter-based) CRS with no internal guard.
- `r.support` description says "Specific catchment area," which technically differs from what's actually computed (total contributing area, not normalized by contour width).

**Downstream consumers:** Final export only (`catchment_area_m2`) — not consumed by any other pipeline function.

---

### `compute_mws_connectivity()`

**Signature:**
```python
def compute_mws_connectivity(
    micro_watersheds_rast: str,
    flow_dir_rast: str,
    pour_pts: dict,
    output_geojson: Path,
) -> tuple[dict, dict, np.ndarray]
```

Builds a directed basin-adjacency graph by checking, for each basin's pour point, which basin the flow direction points into immediately downstream.

**Parameters:** `micro_watersheds_rast`, `flow_dir_rast` (**`r.watershed`'s encoding**), `pour_pts` (from `compute_pour_points`), `output_geojson`.

**Returns:** `(edges: dict[tuple[int,int], bool], basin_centroids: dict[int, tuple[float,float]], basin_ids: np.ndarray)`.

**Behavior:** Computes approximate basin centroids (mean of member-cell coordinates). For each pour point, resolves the single D8-downstream neighbor cell; if it belongs to a different basin, records a directed edge. Writes centroid-to-centroid `LineString` features as GeoJSON.

**Known Risks / Suggested Improvements:**
- ⚠️ Single-hop connectivity assumption — relies on pour points being correctly defined as immediate-boundary cells (consistent with `compute_pour_points()`, but the coupling between the two functions is implicit).
- ⚠️ **Orphaned raster** (`micro_watersheds_int`) — same cleanup gap as `compute_pour_points`.
- Centroid is an arithmetic mean, not a true polygon centroid — can fall outside concave/irregular basin shapes (cosmetic only, since it's used purely for visualization).
- Silently drops edges referencing basins missing from `basin_centroids` rather than warning.
- Written directly to `output_dir`, bypassing the `export_outputs()` convention used for other final outputs.

**Downstream consumers:** `edges`/`basin_centroids`/`basin_ids` → `main()`'s attribute-population loop (`downstream_id`, `upstream_ids`, `flow_direction` columns on `watersheds_vect`).

---

### `compute_catchments_with_stream_order()`

**Signature:**
```python
def compute_catchments_with_stream_order(
    streams_rast: str,
    strahler_rast: str,
    flow_dir_rast: str,
    output_rast: str = "catchment_stream_order",
) -> str
```

Delineates a sub-catchment for every stream segment, then relabels each sub-catchment's cells with that segment's Strahler order — producing a full-coverage "which stream order do I drain into" raster.

**Parameters:** `streams_rast`, `strahler_rast` (cell-aligned with `streams_rast`), `flow_dir_rast` (**must use `r.stream.extract`'s encoding**, fed to `r.stream.basins`), `output_rast`.

**Returns:** `str` — echoes `output_rast`.

**Behavior:**
1. Aligns region to `flow_dir_rast` (`g.region -a`) — **global, unrestored mutation**.
2. Temporarily backs up and removes any active mask (needed for full-extent basin delineation), restored via `try`/`finally`.
3. Runs `r.stream.basins` → `seg_basins_rast`.
4. Joins segment ID → Strahler order via `r.stats -cn`.
5. Reclassifies `seg_basins_rast` → `output_rast` via `r.reclass` rules file.
6. Cleans up temp raster/rules file; sets metadata via `r.support`.

**Known Risks / Suggested Improvements:**
- ⚠️ **Region mutation is never restored** — since `merge_small_watersheds()` (called next in `main()`) depends on `gs.region()` for its area calculations, any extent/resolution difference here could silently propagate. Recommend saving/restoring the prior region.
- Hardcoded mask-backup name (`tmp_mask_backup`) — would collide under concurrent/parallel invocation.
- `r.stats -cn` output parsed via manual `str.split()` — fragile to GRASS version changes.
- No validation that `flow_dir_rast` uses the expected `r.stream.*` encoding (distinct from `r.watershed`'s).
- Mask handling correctly uses `try`/`finally` — a good pattern other functions in this module could adopt.

**Downstream consumers:** Final export only (`catchment_stream_order`).

---

### `export_outputs()`

**Signature:**
```python
def export_outputs(
    output_dir: str | Path,
    rasters_to_export: dict[str, str],
    vectors_to_export: dict[str, tuple[str, str]],
) -> None
```

Batch-exports a dictionary of GRASS rasters to GeoTIFF and vectors to GeoJSON into a flat output directory.

**Parameters:** `output_dir`, `rasters_to_export` (name → GRASS raster name), `vectors_to_export` (name → `(GRASS vector name, geometry type)`).

**Behavior:**
- Rasters: `r.out.gdal`, `format="GTiff"`, `type="Float32"` (hardcoded for all rasters), `COMPRESS=LZW,PHOTOMETRIC=MINISBLACK`, `flags="f"` (forces export past type-safety checks).
- Vectors: `v.out.ogr`, `format="GeoJSON"`.

**Known Risks / Suggested Improvements:**
- ⚠️ **Hardcoded `type="Float32"` for all rasters**, including integer-semantic ones (`flow_direction`, `streams_raster`, `catchment_stream_order`) — combined with `flags="f"`, integer rasters are silently coerced to float without warning. Recommend per-raster dtype specification, mirroring the `(name, geom_type)` pattern already used for vectors.
- No per-file error handling — one failed export aborts the entire batch with no partial-success summary.
- Flat output directory with no manifest describing what each file represents/its units/provenance.
- `mws_connectivity.geojson` bypasses this function entirely (written directly by `compute_mws_connectivity()`), creating an inconsistent export path.

**Called by:** `main()`, as the final substantive pipeline step.

---

### `main()`

**Signature:**
```python
def main() -> None
```

Orchestrates the full pipeline end-to-end. See [Architecture / Pipeline Flow](#architecture--pipeline-flow) for the high-level sequence diagram.

**Notable implementation details, in execution order:**

1. **Input & Setup** — reads shapefile, saves boundary preview plot. ⚠️ `plt.show()` is called here — **blocks execution** in interactive-backend environments; should be removed or gated for batch/headless use.
2. **DEM Acquisition** — buffers bbox (`0.1°`, hardcoded), resolves UTM EPSG, downloads DEM via `DEMDownloader` (worker/retry counts hardcoded, not CLI-exposed). `dem_label` logic checks `CONFIG["DEM"] == "FABDEM"`, which is currently dead code since `CONFIG["DEM"] = "srtm30"`.
3. **GRASS Session & DEM Import** — derives GRASS location name from output folder name. Reprojects DEM via a **raw `subprocess.run(["gdalwarp", ...])` call with no `check=True`** — failures here silently propagate to a less-informative downstream error. Imports DEM/watershed into GRASS; mask removal wrapped in a **bare `except: pass`**, which should be narrowed. A DEM preview plot is generated but never saved (`plt.close()` without `savefig`) — dead code.
4. **Depression Analysis & Flow Routing** — `natural_depressions()` (diagnostic, discarded return), `calculate_flow_accumulation()`.
5. **Stream Extraction & Ordering** — `r.stream.extract` (user threshold), `r.stream.order`, `compute_catchments_with_stream_order()` (runs **before** merging, region-mutation risk noted above).
6. **Watershed Merging & Attribute Cleanup** — `merge_small_watersheds()`; joins/drops columns on `streams_with_order` via a **hardcoded column allowlist** that should be centralized as a documented constant.
7. **Pour Points, Catchment Area, Connectivity** — `compute_pour_points()`, `compute_catchment_area()`, `r.to.vect`, `compute_mws_connectivity()`.
8. **Attribute Population** — adds `basin_id`/`downstream_id`/`upstream_ids`/`flow_direction` columns to `watersheds_vect`. ⚠️ **Per-basin loop issues up to three individual `v.db.update` GRASS subprocess calls per basin** — a significant scalability bottleneck for large basin counts; recommend batching via a CSV-join pattern (as already used in `compute_pour_points`) rather than per-row subprocess calls.
9. **Export** — removes mask, assembles export dicts, calls `export_outputs()`, closes GRASS session if applicable.

**Known Risks / Suggested Improvements (pipeline-level, highest priority first):**
- ⚠️ Blocking `plt.show()` call.
- ⚠️ Unchecked `gdalwarp` subprocess call.
- ⚠️ Per-basin attribute-update loop (biggest likely scalability bottleneck in the whole pipeline).
- ⚠️ Global GRASS region mutation from `compute_catchments_with_stream_order()` never restored before the region-dependent `merge_small_watersheds()` call.
- Two parallel flow-direction rasters threaded through different branches — significant cognitive load for maintainers; a short "which direction raster feeds which function" reference table would help.
- Dead plot-generation code (step 3).
- Bare `except: pass` around mask removal.
- Hardcoded configuration scattered throughout (buffer degrees, DEM download tuning, `HYPER_PARAM`, column allowlist) — none CLI-exposed.
- No overall error handling / checkpointing — a failure partway through forces a full restart, including slow DEM download and depression-filling steps.

**Calls (in order):** `parse_args`, `get_utm_epsg_for_bbox`, `setup_grass_session`, `dem_preprocessing`, `natural_depressions`, `calculate_flow_accumulation`, `compute_catchments_with_stream_order`, `merge_small_watersheds`, `compute_pour_points`, `compute_catchment_area`, `compute_mws_connectivity`, `export_outputs`.

---

## Module: `dem_downloader.py`

Standalone, reusable module for downloading DEM tiles from the OpenTopography Global DEM API in parallel, with per-tile retry/backoff, local disk caching, and final mosaic/merge into a single compressed GeoTIFF. Has no hard dependency on GRASS or the rest of the pipeline; exposes its own CLI.

### Module-Level Constants

**`DEM_REGISTRY`** — maps short `dem_key` strings (`"cop30"`, `"srtm30"`, etc.) to OpenTopography's `demtype` parameter, resolution, and description. Single source of truth for supported DEM products — add a dataset by adding an entry here, no other code changes needed. Supports: `srtm30`, `srtm90`, `cop30`, `cop90`, `nasadem`, `alos30`, `srtm15p`.

**`OPENTOPO_URL`** — fixed API endpoint.

### Helper Functions

#### `_load_api_key(api_key: Optional[str]) -> str`
Resolves the API key via priority chain: explicit argument → `OPENTOPOGRAPHY_API_KEY` env var → `~/.opentopography.txt`. Raises `EnvironmentError` with setup instructions if none found.

- No format/length validation on the resolved key — invalid-but-nonempty keys fail later at request time rather than at startup.

#### `_tile_bbox(south, north, west, east, tile_deg) -> list[tuple]`
Splits a bounding box into a grid of `tile_deg`×`tile_deg` tiles, clipped to true bounds via `math.ceil`. Coordinates rounded to 6 decimal places.

- No validation that `south < north`/`west < east` — malformed input silently produces zero tiles rather than a clear error.

### Class: `DEMDownloader` (`@dataclass`)

**Fields:** `dem_key`, `south`/`north`/`west`/`east`, `output` (default `"output_dem.tif"`), `tile_deg` (1.0), `max_workers` (6), `max_retries` (5), `retry_delay` (3.0), `cache_dir` (`./dem_cache`), `api_key` (`None`); internal `_api_key`, `_dem_type`, `_lock`, `_progress`.

**`__post_init__`** — validates `dem_key`, resolves `_dem_type`/`_api_key`, creates `cache_dir`.

#### `run(self) -> str`
Public entry point: tiles the AOI → downloads all tiles → raises `RuntimeError` if zero succeeded → logs a warning (not an error) on partial failure → merges → returns output path.

- Partial-failure runs (some tiles missing) are indistinguishable from full success at the return-value level — only the log output differentiates them. Consider returning `(path, failed_count)` instead of a bare `str`.

#### `_download_all(self, tiles) -> list[str]`
Submits all tiles to a `ThreadPoolExecutor`, collects results via `as_completed`, tracks thread-safe progress via `_lock`.

#### `_download_tile_with_retry(self, bounds) -> Optional[str]`
Core per-tile logic: cache check → request → **content-type validation** (defends against OpenTopography's known quirk of returning HTML/XML/JSON error pages with HTTP 200) → streamed download to `.tmp` → raster validity check → atomic rename → retry with exponential backoff (capped at 60s) on failure.

- ⚠️ **Bug**: on `requests.RequestException` raised *during* `requests.get()` itself (e.g., connection timeout), `response` is undefined, and the exception handler's `print(f"Status Code: {response.status_code}")` raises `UnboundLocalError`, masking the original exception. Needs a guard or removal.
- Redundant nested `with rasterio.open(tmp_path)` block — opens the file twice; should be simplified to a single `with`.

#### `_record_done(self)`
Thread-safe progress counter increment — correctly implemented.

#### `_merge(self, tile_paths) -> str`
Merges tiles via `rasterio.merge.merge(..., resampling=Resampling.nearest)` (correct choice for elevation data — avoids interpolation artifacts at seams), writes with `COMPRESS=LZW`, tiled 512×512 blocks, `bigtiff="IF_SAFER"`.

- No pre-merge CRS/resolution consistency check across tiles.
- Input datasets opened via list comprehension without cleanup guard on partial failure.

### CLI
Standalone `argparse` interface exposing all `DEMDownloader` fields as flags — straightforward 1:1 mapping, no notable issues.

### Integration Notes
`main()` in `hydrological_analysis.py` hardcodes `dem_key`, `tile_deg`, `max_workers`, `max_retries` — none exposed via the pipeline's own CLI despite `DEMDownloader` already supporting full configurability. Consider threading these through as additional pipeline flags. `cache_dir` defaults to `./dem_cache` relative to CWD (not nested under `--output`), meaning repeated runs from different directories won't share a cache, and concurrent runs from the same directory could race on it.

---

## Deployment: `Dockerfile`

Builds a reproducible container image bundling GDAL, GRASS GIS (with two non-default extensions), and all Python dependencies.

### Base Image
```dockerfile
FROM ghcr.io/osgeo/gdal:ubuntu-small-3.12.2
```
Official OSGeo GDAL image (GDAL 3.12.2, Ubuntu-small).

### Environment Variables
```dockerfile
ENV DEBIAN_FRONTEND=noninteractive PYTHONUNBUFFERED=1
```
Suppresses interactive `apt` prompts; forces unbuffered stdout/stderr so pipeline logging appears in real time via `docker logs`.

### System Packages
Installs `grass`, `grass-dev`, `gdal-bin`, `libgdal-dev`, `build-essential`, `make`, Python tooling, `git`, `ca-certificates`. `apt-get clean && rm -rf /var/lib/apt/lists/*` in the same layer keeps image size down.

### GRASS Extensions

**`r.stream.order`** — installed via a throwaway GRASS location purely to invoke `g.extension`, from the official GRASS Addons repository default source.
- ⚠️ **No version pinning** — `g.extension` installs whatever is current at build time; two builds on different dates could install different addon versions with no build-time indication.

**`r.stream.basins`** — installed from a **fork** (`mastershubham/grass-addons`, branch `grass8`), not the official OSGeo repository, via an efficient shallow/blobless/sparse checkout.
- ⚠️ **Not the upstream/official module** — the rationale for this fork isn't documented in-repo; should be added as an inline comment (what bugfix/patch it provides).
- ⚠️ **Pinned to a mutable branch, not a commit/tag** — a future push to `grass8` silently changes what gets installed on rebuild. Recommend pinning to a commit SHA or tagged release.
- Single point of failure: depends on a personal (non-org) GitHub account remaining available.

### Python Environment
```dockerfile
RUN python3 -m venv /opt/venv --system-site-packages
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt
ENV PATH="/opt/venv/bin:$PATH"
```
`--system-site-packages` is a deliberate and important choice: it lets the venv inherit GRASS's system-installed Python bindings while isolating pipeline-specific pip dependencies.

- Worth checking `requirements.txt` doesn't pin a package version (e.g., `numpy`) that conflicts with what GRASS's system Python expects.

### Source Copy
```dockerfile
COPY . .
```
Placed after dependency installation to preserve Docker layer caching on source-only edits.

- No `.dockerignore` referenced/visible — risk of bundling `.git/`, `__pycache__/`, local cache/output directories, or accidentally-committed credential files into the image. Should be confirmed/added.

### Non-Root User (Currently Disabled)
```dockerfile
# RUN useradd -m appuser && chown -R appuser /app
# USER appuser
```
⚠️ **The container currently runs as root.** Flagged by the developer's own comment as a known, unaddressed gap. Re-enabling requires also verifying write access to mounted output/GRASS-database volumes (which `chown -R appuser /app` alone doesn't cover).

### Default Command
```dockerfile
CMD ["python3", "hydrological_analysis.py", "--help"]
```
Safe default (prints help rather than running a job); requires explicit command override to perform actual work.

### Consolidated Risk Summary (Priority Order)
1. Root user enabled.
2. Unpinned `r.stream.order` version; branch-pinned (not commit-pinned) `r.stream.basins` fork.
3. Undocumented rationale for the custom fork; single point of failure.
4. No visible `.dockerignore`.
5. `requirements.txt` pinning unverified.

---

## Getting Started

### For End Users

```bash
docker pull shubham8625/hydro-pipeline:latest
git clone https://github.com/mastershubham/hydro_stack/
cd hydro_stack
docker run -it -w $(pwd) -v $(pwd):$(pwd) <name_of_the_image> bash
```

Mounts the current host directory into the container at the identical absolute path (`-w` + `-v $(pwd):$(pwd)`), so relative paths behave identically on both sides.

Inside the container:
```bash
echo "OPEN_TOPOGRAPHY_KEY" > ~/.opentopography.txt
python hydrological_analysis.py --shp ./data/masalia_tehsil_boundary.shp --output masalia --grassdb ~/grassdata
```

> ⚠️ **API key persistence risk**: `~/.opentopography.txt` is written to the container's ephemeral filesystem layer and is **lost** on the next `docker run` (a fresh container each time), unless the container is reused via `docker start`/`docker exec` instead. Preferred alternatives:
> 1. Pass the key via `-e OPENTOPOGRAPHY_API_KEY="..."` at `docker run` time (no persistent file needed).
> 2. Mount the key file directly: `-v ~/.opentopography.txt:/root/.opentopography.txt`.

`--shp`, `--output`, `--grassdb` map directly to `parse_args()`'s CLI flags. `--threshold` and `--min_watershed_size` also exist (see `parse_args()` docs) but aren't shown in the quick-start example — worth a pointer to `--help`.

### For Developers

Identical to the end-user flow, except the image is built locally rather than pulled:
```bash
git clone https://github.com/mastershubham/hydro_stack
cd hydro_stack
docker build -t <name_of_the_image> .
```
All subsequent mount/API-key/run steps are identical to the end-user section (including the same persistence caveat above).

> **Maintenance note:** the end-user and developer sections are near-duplicates apart from the image-acquisition step. Consider consolidating into a single "Running the container" section with only `pull` vs. `build` branching, to avoid the two copies drifting out of sync.

### Visualizing Micro-watershed Connectivity

```bash
docker run -it -w $(pwd) -v $(pwd):$(pwd) <name_of_the_image> bash
python visualize_mws_connectivity.py
```

Presumably consumes `mws_connectivity.geojson` (produced by `compute_mws_connectivity()`) to render the basin drainage graph.

> **Documentation gap:** `visualize_mws_connectivity.py`'s source has not yet been reviewed — its expected inputs, CLI arguments, and output format (saved file vs. interactive window) should be documented once available. If it uses `matplotlib.pyplot.show()`, the same blocking-call risk flagged in `main()` may apply here too.

---

## Conclusion

### Summary

This pipeline automates the full hydrological analysis workflow — DEM acquisition, conditioning, D8 flow routing, stream extraction/ordering, micro-watershed delineation and merging, pour-point identification, and basin connectivity graph construction — orchestrated end-to-end by `main()`, backed by a GRASS GIS engine provisioned via a reproducible Docker image. The design leans heavily on mature, well-validated GRASS modules for core hydrological correctness, supplemented by custom NumPy-vectorized post-processing for functionality GRASS doesn't natively provide.

### Priorities for Maintainers

- **Two parallel flow-direction encodings** are threaded through different branches of the pipeline — the most likely source of a subtle future bug if a new function pairs the wrong direction raster with a given function.
- **Global GRASS state (region, mask) is mutated without consistent restoration** in several places, most notably `compute_catchments_with_stream_order()` — this coupling should be made explicit or covered by a regression test.
- **Reproducibility gaps at the infrastructure layer** (unpinned GRASS addon, branch-pinned custom fork) mean a rebuilt image isn't guaranteed to match a prior build's behavior — worth resolving before this tool is relied on for time-series or cross-site comparisons.
- **Minor dead code / unused parameters / uncleaned intermediate state** exist in a few places (`dem_rast` in `compute_catchment_area`, orphaned `micro_watersheds_int` rasters, the `natural_depressions` export reference) — low risk, but worth a cleanup pass.
- **Performance headroom** exists in `compute_pour_points()`'s per-cell Python loop and `main()`'s per-basin attribute-update loop — both good candidates for the vectorization pattern already proven in `merge_small_watersheds()`.

### Suggested Next Steps

1. Pin GRASS addon versions in the Dockerfile for build reproducibility.
2. Re-enable the non-root user.
3. Fix the `response.status_code` `UnboundLocalError` risk in `dem_downloader.py`.
4. Add an integration test running the full pipeline against a small fixed watershed, asserting on output counts/basic raster statistics.
5. Consolidate duplicated README setup instructions and resolve the API-key persistence gap.
6. Document `visualize_mws_connectivity.py` once its source is available.
7. Add a consolidated Output Reference (data dictionary) covering every exported file/column, its units, and source function.

None of this requires a structural rewrite — the underlying hydrological logic is sound and well-grounded in standard methods. The remaining work is largely about tightening reproducibility, cleaning up incidental complexity, and closing a few sharp edges.

---

## License

**MIT License** — Copyright (c) 2026 Shubham Kumar.

```
MIT License

Copyright (c) 2026 Shubham Kumar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Practical implications for contributors:**
- Contributions are implicitly licensed under the same MIT terms unless otherwise stated — worth an explicit line in a future `CONTRIBUTING.md`.
- **Third-party/bundled dependency licenses are not covered by this notice**:
  - **GRASS GIS** — GNU GPL v2+. Invoked as an external tool (subprocess/Python bindings), not statically linked/bundled into this codebase's source, which generally keeps this project's own MIT licensing unaffected — but this distinction may matter differently for the distributed Docker image (which *does* bundle a GRASS installation) versus the source code alone.
  - **The custom `r.stream.basins` fork** — inherits GRASS Addons' GPL-family licensing.
  - **`richdem`, `whitebox_workflows`, `rasterio`, `geopandas`, `requests`, etc.** — each carries its own license; worth a one-time audit rather than an assumption, particularly for `whitebox_workflows`.
- Recommend adding a short **Third-Party Licenses** note if the Docker image is ever distributed as a standalone bundle, so downstream users have a clear picture of the full licensing stack.
