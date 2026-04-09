# River Tyne Bathymetry Survey

## 📋 Project Overview

Comprehensive bathymetric survey analysis of the River Tyne near Prudhoe, Northumberland. Two separate datasets analyzed covering different areas of the river, with detailed 3D visualization, contour mapping, and Google Maps overlay.

**Location:** 55.004°N, -1.898°W (River Tyne, Prudhoe, Northumberland, UK)
**Date Analyzed:** 2026-04-07
**Data Source:** Sonar/GPS depth measurements

---

## 📊 Dataset 1: Shallow Survey Area

### File Details
- **Original File:** `bathymetry_01.xls` (Excel 97-2003 format)
- **Cleaned File:** `bathymetry_01_cleaned.xlsx`
- **Total Records:** 19,293 rows
- **Valid Data Points:** 1,252 (6.5% of total)
- **Filtered Out:** 18,040 rows with zero coordinates (GPS dropouts)

### Survey Specifications
- **Latitude Range:** 55.004219°N to 55.004604°N
- **Longitude Range:** -1.898843°W to -1.898375°W
- **Survey Area:** ~52m × 43m (very small, localized area)
- **Depth Range:** 0.739m to 3.176m
- **Mean Depth:** 2.189m
- **Median Depth:** 2.401m

### Data Columns
1. Latitude (decimal degrees)
2. Longitude (decimal degrees)
3. Depth in Metres
4. Temperature (°C)
5. Time (Unix timestamp in milliseconds)

### Key Findings
- Shallow water environment, likely a river inlet or harbor area
- Significant GPS dropout rate (93.5% invalid coordinates)
- Deepest channel: 3.18m
- Shallowest areas: 0.74m (near banks/edges)
- Interpolated deepest point: 5.19m (after cubic interpolation)

---

## 📊 Dataset 2: Extended Survey Area

### File Details
- **Original File:** `depth_map_data.csv`
- **Total Records:** 54,789 rows
- **Valid Data Points:** 4,797 (8.8% of total)
- **Filtered Out:** 49,992 rows with zero coordinates

### Survey Specifications
- **Latitude Range:** 55.003246°N to 55.005363°N
- **Longitude Range:** -1.899688°W to -1.893410°W
- **Survey Area:** ~401m × 236m (9.5 hectares)
- **Depth Range:** 0.790m to 10.430m
- **Mean Depth:** 5.398m

### Key Findings
- Much larger survey area than Dataset 1
- Significantly deeper water (up to 10.43m vs 3.18m)
- Likely mapping the main River Tyne channel
- Deeper channel suggests navigable waterway
- Similar GPS dropout pattern (91% invalid)

---

## 🗺️ Visualizations Created

### 1. 3D Bathymetry Plots
**Files:**
- `bathymetry_3d_plot.png` (Dataset 1)
- `depth_map_3d.png` (Dataset 2)

**Features:**
- Z-axis inverted (deeper = lower, matching real-world depth)
- Terrain colormap (blue = shallow, brown = deep)
- Viewing angle optimized at 25° elevation, 225° azimuth
- Cubic interpolation for smooth surface

### 2. Contour Maps
**Files:**
- `bathymetry_contour_map.png` (Dataset 1)
- `depth_map_contour_fixed.png` (Dataset 2 - lat/lon scale)
- `depth_map_contour_meters.png` (Dataset 2 - metric scale)

**Features:**
- Top-down view with labeled depth contours
- 25 filled contour levels
- 15 labeled contour lines
- Actual data points overlaid (semi-transparent)
- Statistics panel with survey metadata

### 3. Google Maps Overlay
**File:** `bathymetry_google_maps.html`

**Interactive Features:**
- Satellite imagery base layer
- Heatmap overlay showing depth variations
- Color gradient: Blue (shallow) → Yellow/Orange (deep)
- Red marker on deepest point (3.18m)
- Blue marker on shallowest point (0.74m)
- White boundary showing survey area
- Opacity slider for adjusting overlay transparency
- Info panel with survey statistics
- Fully zoomable and pannable

**Access:** Open HTML file in any web browser

---

## 🔧 Technical Details

### Data Processing Pipeline

1. **File Conversion**
   - Original `.xls` files converted to CSV using LibreOffice headless mode
   - Modern `.xlsx` format created with openpyxl

2. **Data Cleaning**
   - Filtered rows where Latitude = 0 or Longitude = 0
   - Removed GPS dropout/invalid readings
   - Retained only valid coordinate pairs

3. **Interpolation Method**
   - **Algorithm:** Cubic interpolation (scipy.interpolate.griddata)
   - **Grid Resolution:** 100×100 (Dataset 1), 150×150 (Dataset 2)
   - **Fill Value:** NaN for extrapolated regions

4. **Coordinate Conversion**
   - Lat/Lon to meters conversion for metric scale maps
   - At 55°N latitude:
     - 1° latitude ≈ 111,320 meters
     - 1° longitude ≈ 63,800 meters

### Software Stack
- **Python 3.12**
- **Libraries:**
  - openpyxl (Excel I/O)
  - numpy (numerical computing)
  - matplotlib (plotting)
  - scipy (interpolation)
  - csv (data parsing)

### Map Styling
- **Colormap:** `terrain_r` (reversed terrain)
  - Deep water: Brown/orange tones
  - Shallow water: Blue/cyan tones
- **Contour Levels:** Auto-scaled based on depth range
- **Grid Resolution:** High-resolution for smooth surfaces

---

## 📍 Geographic Context

### Location Details
**Coordinates:** 55.004°N, 1.898°W

**Nearby Landmarks:**
- Prudhoe, Northumberland (riverbank town)
- River Tyne main channel
- ~20km west of Newcastle upon Tyne
- ~15km from Hadrian's Wall

**River System:**
- **River:** Tyne
- **Tributaries:** North Tyne and South Tyne converge near Hexham
- **Mouth:** North Sea at Tynemouth
- **Total Length:** ~118 km

### Survey Area Characteristics
- **Dataset 1:** Small inlet/harbor area (52m × 43m)
- **Dataset 2:** Main river channel section (401m × 236m)
- **Water Type:** Freshwater river transitioning to tidal estuary downstream
- **Navigation:** Historically navigable for small vessels

---

## 📈 Data Quality Assessment

### GPS Accuracy Issues
- **Dropout Rate:** 91-93% of records have zero coordinates
- **Likely Causes:**
  - Sonar interference with GPS signal
  - Poor satellite visibility in narrow river valley
  - Equipment malfunction during recording
  - Data logging errors

### Depth Measurement Quality
- **Consistency:** Good consistency in retained data
- **Range:** Realistic for river environment
- **Temperature:** Constant at 18°C or 22°C (likely water temperature)
- **Spatial Coverage:** Good distribution within valid coordinate areas

### Recommendations for Future Surveys
1. Use RTK-GPS for improved positional accuracy
2. Implement data validation during collection
3. Log GPS quality metrics (HDOP, satellite count)
4. Use multiple positioning systems (GPS + GLONASS + Galileo)
5. Post-process with known reference points

---

## 🔗 Related Data

### River Tyne Elevation Profile
- **Source (South Tyne):** ~610m elevation (Cross Fell, Pennines)
- **Source (North Tyne):** ~450m elevation (Scottish Borders)
- **Confluence:** ~50m elevation (near Hexham)
- **Survey Location:** ~45m elevation (estimated)
- **Mouth:** 0m (North Sea at Tynemouth)

### Comparison with Other UK Rivers
| River | Length | Tidal Limit | Max Depth |
|-------|--------|-------------|-----------|
| Tyne | 118 km | Newcastle | ~10m (this survey) |
| Thames | 346 km | Teddington | ~20m |
| Severn | 354 km | Gloucester | ~15m |

---

## 📁 File Repository

### Raw Data
- `bathymetry_01.xls` (19,293 rows, original format)
- `depth_map_data.csv` (54,789 rows)

### Processed Data
- `bathymetry_01_cleaned.xlsx` (1,252 valid records)

### Visualizations
- `bathymetry_3d_plot.png` (3D surface, Dataset 1)
- `bathymetry_contour_map.png` (Contour map, Dataset 1)
- `depth_map_3d.png` (3D surface, Dataset 2)
- `depth_map_contour_fixed.png` (Contour with lat/lon, Dataset 2)
- `depth_map_contour_meters.png` (Contour with metric scale, Dataset 2)
- `bathymetry_google_maps.html` (Interactive overlay)

### Documentation
- `DOWNLOADS_CLEANUP_GUIDE.md` (File organization guide)

---

## 🎯 Applications

### Potential Uses
1. **Navigation Planning**
   - Identify navigable channels
   - Avoid shallow areas
   - Plan vessel routes

2. **Environmental Monitoring**
   - Baseline for sediment studies
   - Habitat mapping
   - Erosion monitoring

3. **Flood Modeling**
   - River capacity calculations
   - Flow simulation inputs
   - Inundation mapping

4. **Engineering**
   - Bridge foundation planning
   - Dredging requirements
   - Underwater infrastructure

5. **Recreation**
   - Fishing spot identification
   - Kayaking/canoeing route planning
   - Safety information

---

## 📝 Observations

### Bathymetric Features Identified

**Dataset 1 (Small Area):**
- Relatively uniform shallow depth
- Gentle depth gradient
- No significant channels or depressions
- Possible inlet or side channel

**Dataset 2 (Extended Area):**
- Clear deep channel running through survey area
- Distinct depth gradient from banks to channel
- Maximum depth 10.43m indicates main navigation channel
- Shallow edges (<1m) along riverbanks
- Channel width approximately 100-150m

### Hydrological Interpretation
- Flow direction: Generally west to east (towards North Sea)
- Deeper channel suggests active scouring/erosion
- Shallow edges indicate sediment deposition
- Depth variation suggests meandering river morphology

---

## 🔄 Future Work

### Potential Extensions
- [ ] Merge datasets to create comprehensive survey map
- [ ] Temporal analysis (if repeat surveys available)
- [ ] Sediment type classification from depth patterns
- [ ] Flow velocity modeling based on bathymetry
- [ ] 3D mesh export for GIS integration
- [ ] Volume calculations for dredging estimates
- [ ] Cross-section profiles at key locations
- [ ] Integration with Environment Agency flood data

### Data Enhancement
- [ ] Obtain high-resolution DEM for surrounding terrain
- [ ] Correlate with river flow/stage data
- [ ] Add water quality measurements
- [ ] Include sediment sampling results
- [ ] Compare with historical bathymetric surveys

---

## 📚 References

### Data Sources
- Bathymetric survey data (sonar/GPS measurements)
- Google Maps API (satellite imagery overlay)

### Methods
- Cubic interpolation for surface generation
- Terrain colormap for depth visualization
- Geographic coordinate system (WGS84)

### Tools Used
- Python (data processing and visualization)
- matplotlib (plotting library)
- scipy (scientific computing)
- Google Maps JavaScript API (interactive mapping)

---

## Tags
#bathymetry #river-tyne #surveying #geospatial #hydrology #mapping #3d-visualization #northumberland #gis #data-analysis

---

## Quick Links
- [[BWAC Summer League 2026]] - Related angling club website project
- [[Tyne CSO Storm Overflow Project]] - Sewage spill mapping project
- Northumbrian Water DWMP - Water company drainage plans

---

*Last Updated: 2026-04-07*
*Location: River Tyne, Prudhoe, Northumberland, UK*
