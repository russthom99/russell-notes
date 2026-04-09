# River Tyne DTM Project

#GIS #Python #LiDAR #DTM #RiverTyne

## Overview

A project to produce a Digital Terrain Model (DTM) of the River Tyne corridor using 1m resolution LiDAR data from the Environment Agency. The final output includes a hillshaded terrain map with a custom colourmap highlighting the river channel, and a long profile of the river from west to east.

---

## Data Source

**Environment Agency LiDAR — National LiDAR Programme**
- Portal: https://environment.data.gov.uk/DefraDataDownload/?Mode=survey
- Product: DTM (Digital Terrain Model)
- Resolution: 1m
- Format: GeoTIFF (`.tif`)
- CRS: EPSG:27700 (British National Grid)

### Tiles Downloaded (12 total)

| Row | Tiles (west → east) |
|-----|---------------------|
| North | NY96nw, NY96ne, NZ06nw, NZ06ne, NZ16nw, NZ16ne |
| South | NY96sw, NY96se, NZ06sw, NZ06se, NZ16sw, NZ16se |

---

## Python Environment

### Libraries Required

```bash
pip3 install rasterio numpy matplotlib scipy
```

### Key Libraries Used

- `rasterio` — loading GeoTIFF tiles
- `numpy` — array manipulation and gradient correction
- `matplotlib` — plotting DTM and long profile
- `scipy.ndimage` — smoothing gradient and centreline
- `scipy.signal` — median filter for centreline jump removal

---

## Processing Steps

### 1. Load and Stitch Tiles

Tiles are loaded individually (rasterio merge had issues with nodata handling) and concatenated manually in geographic order — west to east, north row then south row.

```python
def load_tile(folder, filename):
    filepath = os.path.join(folder, filename)
    with rasterio.open(filepath) as src:
        data = src.read(1).astype(float)
        data[data == src.nodata] = np.nan
    return data

north = np.concatenate([load_tile(folder, f) for f in row_north], axis=1)
south = np.concatenate([load_tile(folder, f) for f in row_south], axis=1)
mosaic = np.concatenate([north, south], axis=0)
```

> **Note:** `rasterio.merge` returned all zeros due to the large negative nodata value (`-3.4e+38`). Manual loading and concatenation was the fix.

### 2. West-East River Gradient Correction

The Tyne drops in elevation from west (~30m) to east (~1m at coast). A column-by-column gradient is calculated from the lowest valid elevation in each column, smoothed, then subtracted from the mosaic so the river sits at ~0m everywhere.

```python
river_gradient = np.zeros(cols)
for col in range(cols):
    column_data = mosaic[:, col]
    valid = column_data[~np.isnan(column_data)]
    valid = valid[valid > 0.5]
    if len(valid) > 0:
        river_gradient[col] = np.percentile(valid, 0.5)

river_gradient = uniform_filter1d(river_gradient, size=1000)
gradient_2d = np.tile(river_gradient, (mosaic.shape[0], 1))
mosaic_corrected = mosaic - gradient_2d
```

### 3. Custom Colourmap

A custom colourmap highlights the river channel in deep navy blue with a hard transition to green for the floodplain and valley.

```python
river_colors = [
    (0.0,   '#000080'),  # navy blue    — river channel core
    (0.008, '#0a2d6e'),  # deep blue    — river channel edge
    (0.013, '#1a4a7a'),  # dark blue    — narrow transition buffer
    (0.016, '#7dbf6e'),  # jump to green
    (0.20,  '#7dbf6e'),  # green        — valley sides
    (0.60,  '#8c7045'),  # brown        — higher ground
    (1.0,   '#f0f0f0'),  # white/grey   — hilltops
]
cmap_river = mcolors.LinearSegmentedColormap.from_list(
    'river', [(v, c) for v, c in river_colors])
```

Normalisation: `vmin=-2, vmax=150` applied to `mosaic_corrected`.

### 4. Hillshading

```python
ls = LightSource(azdeg=315, altdeg=45)
elevation_filled = np.where(np.isnan(mosaic), 0, mosaic)
hillshade = ls.hillshade(elevation_filled, vert_exag=15, dx=1, dy=1)

# Blend: 60% colour, 40% hillshade
for i in range(3):
    colour_layer[:, :, i] = colour_layer[:, :, i] * 0.6 + hillshade * 0.4
```

### 5. River Centreline Extraction

River pixels identified from `mosaic_corrected` below a threshold, largest connected region kept as the main channel, centreline traced column by column.

```python
river_threshold = 2.0
river_mask = mosaic_corrected < river_threshold
labelled, _ = label(river_mask)
# Keep largest region, trace median row per column
```

Jump fixing applied using median filter (`kernel_size=1001`) and interpolation over jump sections (`±500 columns`).

**12 jumps detected at columns:** `1594, 1664, 1746, 6170, 6319, 7340, 7352, 7353, 14921, 15072, 27526, 27688`

> Remaining gaps where river shows as green are likely **bridges** — LiDAR captures road/rail surface rather than water level, which is technically correct behaviour.

### 6. Long Profile

```python
elevation_profile = mosaic[centreline_rows_fixed.astype(int), centreline_cols]
elevation_profile_smooth = uniform_filter1d(elevation_profile, size=200)
distance_km = centreline_cols / 1000
```

---

## Outputs

| File | Description |
|------|-------------|
| `tyne_dtm_gradient_corrected.png` | Main hillshaded DTM with river highlighted |
| `tyne_long_profile.png` | Elevation long profile west to east |
| `tyne_centreline.png` | DTM with centreline overlay |

---

## Key Findings

- Elevation range: ~1.4m (coast) to ~268m (upland west)
- River gradient: ~30m in west dropping to ~1m at coast
- Mosaic size: 10,000 × 30,000 pixels (10km × 30km at 1m resolution)
- 12 centreline jumps identified, mostly at bridge crossings and tributary confluences

---

## Known Issues & Notes

- `rasterio.merge` fails silently with this nodata value — always load tiles manually
- Nodata value `-3.4028234663852886e+38` must be matched exactly, not approximated with `< -9000`
- NZ06nw and NZ06ne tiles contain no river — gradient detection returns incorrect values for these tiles
- Bridges appear as green (elevated) rather than blue — this is correct LiDAR behaviour

---

## Possible Next Steps

- [ ] Floodplain delineation
- [ ] Slope and aspect maps
- [ ] Flow accumulation / catchment delineation
- [ ] Add OS map overlays (roads, place names, grid references)
- [ ] Export corrected mosaic as GeoTIFF for use in QGIS
- [ ] Animate a flythrough of the terrain

---

## Script Location

`/Users/russell/Desktop/tyne_dtm/river zero whole mosaic small buffer soft transition colour bands.py`
