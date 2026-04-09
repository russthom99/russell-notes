# Tyne CSO Dashboard — Project Status
**Last updated:** 2026-03-04
**Session paused at:** tyne-spill-map.html — catchment & river overlay work complete

---

## Project Overview

Static multi-page HTML dashboard tracking Northumbrian Water CSO (Combined Sewer Overflow) spills in the River Tyne catchment west of Blaydon, 2020–2024. All files in `tyne-dashboard/`. No build system — self-contained HTML with inline data.

---

## Dashboard Files

| File | Status | Notes |
|------|--------|-------|
| `index.html` | ✅ Unchanged | Landing page, 5-year summary |
| `tyne-spill-chart-2020.html` | ✅ Unchanged | Year chart |
| `tyne-spill-chart-2021.html` | ✅ Unchanged | Year chart |
| `tyne-spill-chart-2022.html` | ✅ Unchanged | Year chart |
| `tyne-spill-chart-2023.html` | ✅ Patched | Otterburn STW sub-catchment corrected: Main Tyne → North Tyne |
| `tyne-spill-chart-2024.html` | ✅ Patched | Otterburn STW sub-catchment corrected: Main Tyne → North Tyne |
| `tyne-spill-map.html` | ✅ Major work this session | See detail below |
| `tyne_catchments.geojson` | ✅ New | Standalone reference copy of EA WFD catchment boundaries |

---

## tyne-spill-map.html — Full Change Log (this session)

### Data — SITES array (CSO markers)
- **119 CSO sites** (was 193 before filtering)
- Removed 62 Derwent catchment sites (water/catchment field contained "DERWENT")
- Removed 12 zero-spill Tyne sites
- Removed Stanhope STW and Fir Tree STW (Wear catchment, not Tyne)
- **Coordinate fixes** (bad NGR→decimal conversions corrected from consents file):
  - `ACOMB CSO`: 54.957 → 54.988 (was showing south of River Tyne; Acomb is north bank)
  - `ACOMB PUMPING STATION`: 54.953 → 54.984 (same issue)
  - `HEXHAM SEWAGE TREATMENT WORKS`: 54.942 → 54.973 (was 3.3km south of actual STW)
- **Otterburn STW** sub-catchment: `Main Tyne` → `North Tyne` (River Rede feeds North Tyne)
- **Warn fields** on 2 sites (shown as red badge in popup):
  - `BROOMHAUGH SEWAGE TREATMENT WORKS`: consent NGR position ~9km south of actual WwTW
  - `WARK STW`: original NGR decimal conversion was erroneous; corrected to north bank

### Location source precedence (enforced)
1. **EA Consent register NGR** — 117 sites (`ngr_source: 'consent'`)
2. **EDM annual return** — 2 sites (`ngr_source: 'edm'`): ADDISON VILLAGE CSO UNIT 3, MID-TYNE NO,3 CSO (no consent NGR match found for either)
3. **OSM** — 0 sites (fully removed)

### Data — WTW_SITES array (treatment works markers)
- WTW layer **fully removed** after iterative cleanup:
  - First pass: removed 20 zero-CSO OSM entries (45 → 25)
  - Second pass: removed all remaining OSM-sourced markers; replaced positions with consent NGR
  - Added back 6 in-catchment WTWs with consent NGRs: Coalburns, Lambley, East Woodburn, Redesmouth, Consett, Lanchester
  - Final removal: all remaining entries showed "Added manually — not in OSM" label in popup (because `osm_id` had been stripped from all entries), user requested removal of all
- `WTW_SITES = []` — array is empty, layer code removed from JS/UI
- Removed: `renderWTW()`, `toggleWTW()`, Show WTWs button, WTW CSS classes, WTW legend entry

### CSO → WTW matching logic (developed, now dormant since WTW layer removed)
Priority order built and tested:
1. Name-stem exact match (strips STW/SPS/WwTW/Sewage Treatment Works/hyphens)
2. Geographic proximity ≤5km (nearest WTW)
3. Unassigned if >5km from any WTW
Key fix: Wall STW / Heddon-on-the-Wall STW cross-contamination resolved by strict word-boundary stem matching (prevented "WALL" matching "HEDDON ON THE WALL")

### New overlays added (inline GeoJSON, embedded in HTML)
**Catchment layer** (`const CATCHMENTS`):
- Source: `Tyne catchment/MC_3103_c3-plan_shapefile/WFD_Surface_Water_Operational_Catchments_Cycle_3.shp`
- 8 EA WFD operational catchment polygons, Derwent (OC 3136) excluded
- BNG (EPSG:27700) → WGS84 converted with Helmert transform, RDP-simplified (30m tolerance)
- Coloured by sub-catchment: Main Tyne `#0ea5e9`, North Tyne `#8b5cf6`, South Tyne `#10b981`
- Semi-transparent fill (8% opacity), 1.5px coloured border
- Tooltip on hover: catchment name, sub-catchment, EA WFD OC ID
- Toggle button: "Catchments" in Overlay control bar

**River layer** (`const RIVERS`):
- Source: `Tyne catchment/MC_3103_c3-plan_shapefile/WFD_River_Water_Bodies_Cycle_3.shp`
- 96 polyline features (7 Derwent reaches excluded), RDP-simplified (20m tolerance)
- Weight 2.5, opacity 0.85 — designed to show through catchment fill
- Coloured by sub-catchment (same scheme as catchments)
- Tooltip: water body name + sub-catchment
- Renders on top of catchment polygons, below CSO dot markers
- Toggled jointly with catchments (hides when Catchments button toggled off)

### Layer render order (back to front)
1. Catchment polygons (`bringToBack()`)
2. River polylines
3. CSO circle markers
4. Blaydon boundary line + label

### Bug fixes
- `SyntaxError: Unexpected identifier 'ment'` — duplicate fragment of NORTH WYLAM SPS entry at end of SITES array; removed stray `ment":"Tyne from...` suffix
- `SyntaxError: Identifier 'filterVal' has already been declared` — duplicate `let filterVal='all'` declaration removed
- Safari rendering failure (lines of text) — missing `<script>` tag and `<div id="map">` restored; broken R.Derwent button fragment removed
- No markers / empty stats tiles — `filterVal` undeclared (fixed by adding to declarations block)

---

## Key Technical Reference

### NGR → WGS84 conversion
Pure Python Helmert transform (no external libraries). Used throughout for all coordinate conversions. Function: `bng_to_wgs84(E, N)` returning `(lat, lon)`.

### Shapefile reading
Pure Python struct parsing (no geopandas/pyshp — not available in VM). Functions: `read_dbf_fixed()`, `read_shp_polygons()`, `read_shp_polylines()`.

### Sub-catchment classification
- **Main Tyne** (`#0ea5e9`): includes Allen tributaries, Pont, Tyne main channel, OC 3005/3478/3480
- **North Tyne** (`#8b5cf6`): OC 3333/3334/3372 (Rede)
- **South Tyne** (`#10b981`): OC 3417/3418

### Key thresholds
- SOAF threshold: >60 spills/year
- Flood alert level: 5.60m at Bywell (23001)
- Storm event: ≥15mm rainfall AND ≥0.3m gauge rise within 2 days
- Site filtering: lat 54.7–55.25°N, west of -1.718°W (Blaydon), exclude Derwent/Team/Ouse Burn etc.

---

## Possible Next Steps

- **Fix Broomhaugh WwTW location** — consent NGR places it ~9km south of actual site; would need correct NGR from NW or field verification
- **2025 data** — when EA publish 2025 EDM Annual Return, follow CLAUDE.md update procedure
- **WTW layer** — if desired back, rebuild using consent NGR positions only (code was removed; re-add `renderWTW` + WTW_SITES with consent-only data)
- **Stamfordham STW** — WTW matched to STAMFORDHAM CSO not STAMFORDHAM SEWAGE TREATMENT WORKS; minor position discrepancy (~400m)
- **Bardon Mill STW** — WTW marker positioned at pumping station NGR, not the STW itself (no direct STW entry in SITES)
- **tyne-spills-storm-analysis.html** — 4-tab storm analysis dashboard created earlier this project; not linked from index.html
