# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git and excluded files

Repository is on GitHub at `https://github.com/russthom99/EDM`. Two large source data files are excluded from git (`.gitignore`) and exist only locally:
- `Consents/Consented Discharges to Controlled Waters with Conditions.accdb` (481 MB)
- `Rainfall/Hexham-Firtrees_all-measures_2002-02-13_to_2026-02-18.csv` (150 MB)

## Project overview

This is an environmental data analysis and visualization project tracking sewage spills (Combined Sewer Overflows) by Northumbrian Water in the River Tyne catchment west of Blaydon, covering 2020–2024. The primary output is a static multi-page HTML dashboard.

There is no build system, package manager, or test runner. All visualizations are self-contained HTML files with data embedded inline as JavaScript constants.

## Dashboard structure (`tyne-dashboard/`)

- `index.html` — Landing page with 5-year summary statistics and navigation
- `tyne-spill-chart-YYYY.html` — Year-by-year analysis (one file per year, 2020–2024)
- `tyne-spill-map.html` — Interactive Leaflet map of 119 CSO sites; includes inline GeoJSON for catchment polygons (`CATCHMENTS`) and river polylines (`RIVERS`)
- `tyne_catchments.geojson` — Standalone reference copy of EA WFD catchment boundaries (BNG→WGS84 converted)

**Standalone HTML files (root of EDM/, not in tyne-dashboard/):**
- `bywell-rainfall-chart.html` — Bywell rainfall analysis
- `tyne-spills-storm-analysis.html` — 4-tab storm analysis dashboard (not linked from index.html)
- `tyne-top-spills.html` — Top spills summary
- `bywell-rainfall-20XX.html` — Per-year rainfall breakdowns (2020–2024)

**Libraries used (CDN, no local installation):**
- D3.js v7.8.5 — all charts (river level, rainfall, spill bar charts, storm events)
- Leaflet 1.9.4 — interactive map in `tyne-spill-map.html`

## Data architecture

All chart data is embedded directly in each HTML file as JavaScript constants at the top of the `<script>` block:

| Constant | Contents |
|----------|----------|
| `D` | Daily river gauge level (m) and mean catchment rainfall (mm) |
| `T` | CSO site list with spills, hours, sub-catchment, lat/lon, NW reason |
| `EV` | Identified storm events (date, rainfall, gauge rise, peak) |
| `ST` | Sub-catchment aggregate totals |
| `ANN` | Annual comparison data (all years, for multi-year bar chart) |
| `MO` | Monthly rainfall and peak gauge summary |
| `RC` | NW stated reason counts for sites exceeding SOAF threshold |

## Key data sources (raw files)

- **EDM Annual Returns** (`EDM_20XX_Storm_Overflow_Annual_Return/`): EA-published Excel files with per-site spill counts, hours, and NW's stated reasons. Main data file is `... - all water and sewerage companies.xlsx`.
- **River gauge data** (`River Levels/`): EA/NRFA CSV exports — primary reference is Bywell station 23001. CSV format: `date,min_level,avg_level,max_level`.
- **Rainfall data** (`Rainfall/`): EA raingauge CSV exports from stations: Haydon Bridge (23004), Barrasford (23015), Alston, Haltwhistle, Hexham-Firtrees, Catcleugh, Chirdon. Used to calculate mean daily catchment rainfall.
- **NW consents** (`Consents/NW_consents.csv`): Permit data for Northumbrian Water sites.
- **Discharge consent PDFs** (`NW extracts/`): EA consent documents for specific catchment locations (D-codes correspond to EA permit reference areas).

## Site filtering criteria

When extracting data from EDM Annual Returns, sites are included only if they meet all of:
- Located in Tyne catchment (keyword matching on catchment/water name)
- Latitude 54.7–55.25°N, west of Blaydon (-1.718°W)
- **Excluded**: Derwent, Team, Ouse Burn, Tees, Wear, Tweed, Wansbeck, Coquet, Northumberland coastal catchments (Belford Burn, Fenham Burn, South Low, etc.), estuarine/tidal sites

Sub-catchment classification (used for colouring throughout):
- **Main Tyne** (`#0ea5e9` blue) — includes Allen tributaries, Pont, Rede
- **North Tyne** (`#8b5cf6` purple)
- **South Tyne** (`#10b981` green)

## Storm event definition

A storm event is identified when: ≥15mm mean daily catchment rainfall AND ≥0.3m gauge rise at Bywell (23001) within 2 days.

## Key thresholds

- **SOAF threshold**: >60 spills/year — NW must report a stated reason (Column W of EDM return)
- **Flood alert level**: 5.60m at Bywell
- **Normal max level**: 4.60m at Bywell
- **EDM coverage warning**: sites with EDM% <90 may undercount actual spills

## Technical patterns (tyne-spill-map.html)

All coordinate and geometry processing uses **pure Python with no external libraries** (geopandas/pyshp not available):
- NGR → WGS84: Helmert transform function `bng_to_wgs84(E, N)` returning `(lat, lon)`
- Shapefile reading: `read_dbf_fixed()`, `read_shp_polygons()`, `read_shp_polylines()`
- Geometry simplification: Ramer-Douglas-Peucker (30m tolerance for polygons, 20m for polylines)

CSO site location source precedence in `SITES` array:
1. EA Consent register NGR (`ngr_source: 'consent'`) — 117 sites
2. EDM annual return (`ngr_source: 'edm'`) — 2 sites (ADDISON VILLAGE CSO UNIT 3, MID-TYNE NO.3 CSO)

Layer render order in map (back to front): catchment polygons → river polylines → CSO circle markers → Blaydon boundary line.

## Updating for a new year

To add a new year's chart (e.g. 2025):
1. Copy an existing `tyne-spill-chart-YYYY.html` as the starting template
2. Extract site data from the new EDM Annual Return Excel file, applying the site filtering criteria above
3. Download river level data from NRFA for Bywell (23001) for the new year
4. Download rainfall CSVs for the catchment gauge stations
5. Calculate mean daily catchment rainfall, identify storm events
6. Replace all data constants (`D`, `T`, `EV`, `ST`, `ANN`, `MO`, `RC`) in the new file
7. Update `ANN` array in all year files to include the new year
8. Add a card for the new year in `index.html` and update 5-year hero statistics
9. Update year navigation links (`.ynav`) in all chart files
