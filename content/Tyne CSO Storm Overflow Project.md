---
tags: [project, environment, water, CSO, tyne, EDM, GIS]
status: paused
priority: high
created: 2026-04-06
updated: 2026-04-07
---

# Tyne CSO Storm Overflow Project

**Status:** 🟡 Paused
**Related:** [[Claude Cowork Dashboard]] | [[NW Consents Database]]
**Project folder:** `~/Claude_projects/BWAC Summer matches/EDM/` (GitHub: https://github.com/russthom99/EDM)
**Instructions files:** [[Instructions/EDM CLAUDE]] | [[Instructions/EDM PROJECT_STATUS]]

---

## INSTRUCTIONS — How to Resume This Project

> *To resume: open the `~/EDM/` folder in Cowork, then say: "Please read CLAUDE.md and PROJECT_STATUS.md and pick up the Tyne CSO project where we left off."*

### What This Project Is

Static multi-page HTML dashboard tracking Northumbrian Water CSO (Combined Sewer Overflow) spills in the River Tyne catchment west of Blaydon, 2020–2024. All dashboard files live in `~/EDM/tyne-dashboard/`. No build system — self-contained HTML with all data embedded inline as JavaScript constants.

### Project Folder Structure (`~/EDM/`)

```
tyne-dashboard/
  index.html                    Landing page, 5-year summary stats + navigation
  tyne-spill-chart-YYYY.html    Year-by-year analysis (2020–2024)
  tyne-spill-map.html           Interactive Leaflet map, 119 CSO sites
  tyne_catchments.geojson       EA WFD catchment boundaries (BNG→WGS84)

bywell-rainfall-chart.html      Bywell rainfall analysis
tyne-spills-storm-analysis.html 4-tab storm analysis (not linked from index)
tyne-top-spills.html            Top spills summary
bywell-rainfall-20XX.html       Per-year rainfall breakdowns (2020–2024)

CLAUDE.md                       Full technical reference (READ THIS FIRST)
PROJECT_STATUS.md               Last session change log
NW_consents.csv                 5,645 NW permit records (converted from Access DB)
tyne-wwtw-dwf-risk-screening.xlsx  DWF risk screening (44 sites)
```

**Libraries (CDN, nothing to install):** D3.js v7.8.5 (charts), Leaflet 1.9.4 (map)

### Data Constants in Each HTML File

| Constant | Contents |
|----------|----------|
| `D` | Daily river gauge level (m) + mean catchment rainfall (mm) |
| `T` | CSO site list: spills, hours, sub-catchment, lat/lon, NW reason |
| `EV` | Identified storm events (date, rainfall, gauge rise, peak) |
| `ST` | Sub-catchment aggregate totals |
| `ANN` | Annual comparison data (all years) |
| `MO` | Monthly rainfall and peak gauge summary |
| `RC` | NW stated reason counts (sites exceeding SOAF threshold) |

### Site Filtering Criteria

Include only sites where ALL are true:
- Located in Tyne catchment (keyword match on catchment/water name)
- Latitude 54.7–55.25°N, west of Blaydon (-1.718°W)
- **Exclude:** Derwent, Team, Ouse Burn, Tees, Wear, Tweed, Wansbeck, Coquet, Northumberland coastal (Belford Burn, Fenham Burn, South Low, etc.), estuarine/tidal sites

### Sub-catchment Colour Scheme

| Sub-catchment | Colour | Notes |
|---|---|---|
| Main Tyne | `#0ea5e9` blue | Includes Allen tributaries, Pont, Rede |
| North Tyne | `#8b5cf6` purple | |
| South Tyne | `#10b981` green | |

### Key Thresholds

- **SOAF threshold:** >60 spills/year (NW must report a stated reason)
- **Flood alert level:** 5.60m at Bywell (23001)
- **Normal max level:** 4.60m at Bywell
- **Storm event:** ≥15mm mean daily catchment rainfall AND ≥0.3m gauge rise at Bywell within 2 days

### Adding a New Year (e.g. 2025)

1. Copy an existing `tyne-spill-chart-YYYY.html` as template
2. Extract site data from new EDM Annual Return Excel, applying site filtering criteria
3. Download river level data from NRFA for Bywell (23001)
4. Download rainfall CSVs for catchment gauge stations
5. Calculate mean daily catchment rainfall; identify storm events
6. Replace all data constants (`D`, `T`, `EV`, `ST`, `ANN`, `MO`, `RC`)
7. Update `ANN` array in **all** year files to include the new year
8. Add a card for the new year in `index.html`; update 5-year hero statistics
9. Update year navigation links (`.ynav`) in all chart files

### Technical Notes (tyne-spill-map.html)

All coordinate/geometry processing uses **pure Python, no external libraries**:
- NGR → WGS84: Helmert transform `bng_to_wgs84(E, N)` → `(lat, lon)`
- Shapefile reading: `read_dbf_fixed()`, `read_shp_polygons()`, `read_shp_polylines()`
- Geometry simplification: Ramer-Douglas-Peucker (30m tolerance polygons, 20m polylines)

CSO location source precedence:
1. EA Consent register NGR (`ngr_source: 'consent'`) — 117 sites
2. EDM annual return (`ngr_source: 'edm'`) — 2 sites

Layer render order (back to front): catchment polygons → river polylines → CSO markers → Blaydon boundary line

### Git Notes

Repo: `https://github.com/russthom99/EDM`
Two large files excluded from git (`.gitignore`):
- `Consents/Consented Discharges to Controlled Waters with Conditions.accdb` (481MB)
- `Rainfall/Hexham-Firtrees_all-measures_2002-02-13_to_2026-02-18.csv` (150MB)

---

## Last Session Summary (2026-03-04)

Paused at: `tyne-spill-map.html` — catchment & river overlay work complete.

**Key changes made:**
- 119 CSO sites in SITES array (reduced from 193 after filtering)
- Removed 62 Derwent catchment sites, 12 zero-spill Tyne sites
- Coordinate fixes: ACOMB CSO, ACOMB PUMPING STATION, HEXHAM STW (all placed 3km south of actual locations)
- Otterburn STW sub-catchment corrected: Main Tyne → North Tyne (River Rede feeds North Tyne)
- Added inline GeoJSON for 8 EA WFD catchment polygons (CATCHMENTS) and 96 river polylines (RIVERS)
- WTW layer fully removed (`WTW_SITES = []`); all related code stripped

---

## DWF Risk Screening Results

File: `~/EDM/tyne-wwtw-dwf-risk-screening.xlsx`

| Tier | Count | Top Site |
|---|---|---|
| 🔴 HIGH | 5 | Howdon STW (score 245) |
| 🟡 MEDIUM | 12 | Allendale STW (score 185, increasing trend) |
| 🟢 LOW | 27 | — |

---

## Next Steps

- [ ] Submit EIR request to Northumbrian Water for actual DWF flow monitoring data
- [ ] Fix Broomhaugh WwTW location (consent NGR places it ~9km south of actual site)
- [ ] Add 2025 EDM data when EA publish the Annual Return — follow CLAUDE.md update procedure
- [ ] Link `tyne-spills-storm-analysis.html` from `index.html`
