# Greystoke Solar Project — Instructions & Session Log

**Property:** 24 Greystoke Park, Newcastle upon Tyne, NE3 2DZ
**Owner:** Russell
**Project started:** 5 April 2026
**Status:** Research & Design phase — paused pending installer quotes

---

## How to Resume This Project

Open the Greystoke Solar folder in Claude (Cowork), share this file, and say:

> "I'd like to continue my solar project at 24 Greystoke Park — please read INSTRUCTIONS.md and pick up where we left off."

Claude will re-read this file and have full context to continue immediately.

---

## Files in This Folder

| File | Description |
|------|-------------|
| `Solar_Design_Report_24_Greystoke_Park.docx` | Full Word report — roof analysis, recommended system, financial summary, next steps |
| `Solar_Financial_Model_24_Greystoke_Park.xlsx` | Excel financial model with Octopus Flux tariff rates — 5 sheets including 20-year cashflow, system sizing comparison, panel technical spec |
| `NE_Solar_Installers_GivEnergy.xlsx` | Top 10 MCS-certified NE installers ranked by GivEnergy specialism, plus a checklist of questions to ask at quote stage |
| `INSTRUCTIONS.md` | This file |

---

## Google Solar API Key

```
AIzaSyDaBEVUFSHopIB8zhKX3OTzlJp4mWdMANU
```

Used to pull real building insights data for the property. To re-run the API call:
- Geocoding endpoint: `https://maps.googleapis.com/maps/api/geocode/json?address=24+Greystoke+Park+NE3+2DZ+UK&key=<KEY>`
- Solar endpoint: `https://solar.googleapis.com/v1/buildingInsights:findClosest?location.latitude=55.02062&location.longitude=-1.62392&requiredQuality=LOW&key=<KEY>`

---

## Key Data from Google Solar API

| Parameter | Value |
|-----------|-------|
| Coordinates | 55.0206°N, 1.6239°W |
| Imagery date | 7 July 2022 |
| Total roof area | 237.13 m² |
| Ground footprint | 191.49 m² |
| Roof segments identified | 7 planes |
| Max possible panels | 71 (28.4 kWp) |
| Max array area | 139.41 m² |
| Peak sunshine hours/yr | 928.76 hrs |
| Carbon offset factor | 478.99 kg CO₂/MWh |
| **South face (Segment 1)** | Azimuth 187°, pitch 35.2°, area 44.45 m², median 916 hrs/yr — BEST face |
| **North face (Segment 2)** | Azimuth 10.9°, pitch 35°, area 81.89 m², median 617 hrs/yr — poor |

---

## Recommended System

| Parameter | Value |
|-----------|-------|
| Panels | 12 × 400 W (all on south-facing slope) |
| System size | 4.8 kWp |
| Annual generation | 4,411 kWh/yr (DC, from API) |
| Roof face | Segment 1 — south (azimuth 187°, pitch 35.2°) |
| South face capacity | Up to 14 panels — 12 fits comfortably |
| Inverter recommendation | **GivEnergy 5.0 kW Gen 3** |
| Battery recommendation | **GivEnergy 9.5 kWh LiFePO4** |
| EV charger | GivEnergy 7 kW (integrated in same app) |
| Hot water diverter | myenergi eddi (~£350 installed) — GivEnergy has no native product |
| Install cost estimate | £7,200 solar + £4,200 battery = ~£11,400 total |

---

## Octopus Flux Tariff Rates (from uploaded file)

### Import (inc. VAT)
| Period | Rate |
|--------|------|
| 02:00–05:00 (off-peak) | 16.51 p/kWh |
| 05:00–16:00 (standard) | 27.52 p/kWh |
| 16:00–19:00 (peak) | 38.53 p/kWh |
| 19:00–02:00 (standard) | 27.52 p/kWh |
| Standing charge | 58.9 p/day |

### Export (excl. VAT)
| Period | Rate |
|--------|------|
| 02:00–05:00 (off-peak) | 4.21 p/kWh |
| 05:00–16:00 (standard) | 9.71 p/kWh |
| 16:00–19:00 (peak) | 27.69 p/kWh |
| 19:00–02:00 (standard) | 9.71 p/kWh |

**Weighted average export rate (based on Newcastle generation profile): 13.31 p/kWh**
**Weighted average self-use saving: 30.27 p/kWh**

---

## Financial Summary (Flux Tariff, 4.8 kWp, No Battery)

| Metric | Value |
|--------|-------|
| Annual benefit | ~£961/yr |
| Installation cost | £7,200 |
| Simple payback | 7.5 years |
| 20-year net return | ~£12,222 |
| Annual CO₂ offset | ~2,112 kg |

With GivEnergy 9.5 kWh battery (~75% self-consumption): **~£1,148/yr → payback ~8.3 yrs on combined cost**

---

## Grid Connection

| Topic | Detail |
|-------|--------|
| DNO | Northern Powergrid (NE3 area) |
| G98 threshold | 3.68 kW / 16A per phase |
| G99 required? | Technically yes for 5 kW inverter |
| G98 workaround | Software-limit export to 3.68 kW using G100-compliant export limiter |
| G100 | Engineering standard for export limitation — built into GivEnergy Gen 3 via EM115/EM418 meter |
| Recommended route | Register at 3.68 kW under G98 with G100 export limiter — standard UK practice for 5 kW hybrids |
| Installer to confirm | That the G100 limiter caps combined solar + battery export at 3.68 kW at the grid connection point |

---

## Inverter/Battery Brand Comparison

| Brand | Flux Compatible | Battery Warranty | Notes |
|-------|----------------|-----------------|-------|
| **GivEnergy** ✅ | Native | 12 years | Recommended — native Flux, G100 built-in, EV charger ecosystem |
| Fox ESS | Manual only | 10 years | Good quality, higher discharge rate, no native Flux |
| Sigenergy | None | 10 years | Innovative but safety recall in 2025, poor support, Trustpilot 2.8★ |
| Growatt | None | 10 years | Budget option, not suitable for Flux optimisation |
| Sungrow | Partial | 10 years | Good alternative to GivEnergy if Flux integration confirmed |
| Fronius GEN24 | Via integration | 10 years | Premium quality, more expensive |

**Key finding:** Intelligent Octopus Flux is only natively compatible with GivEnergy, Enphase, SolarEdge, and Tesla. This is a decisive factor.

---

## Top Installer Recommendations (Northeast)

| Rank | Company | GivEnergy Status | Contact |
|------|---------|-----------------|---------|
| 1 | **ALPS Electrical** (Chester-le-Street) | ✔ Confirmed installs | alpselectrical.com |
| 2 | **EcoFuture** (Sunderland) | ★ Official partner | yourecofuture.com |
| 3 | **Green Spark Electrics** (Durham) | ✔ Confirmed installs | greensparkelectrics.co.uk |
| 4 | **Geowarmth** (North Shields) | ★ MCS GivEnergy accredited | renewablesexcellence.co.uk |

See `NE_Solar_Installers_GivEnergy.xlsx` for full top 10 and question checklist.

---

## Things Still To Do / Decide

- [ ] Contact top 3 installers for quotes (use question checklist in installer spreadsheet)
- [ ] Confirm G98/G100 approach with Northern Powergrid before booking
- [ ] Decide on battery now vs later (adds ~£4,200 but improves payback with Flux)
- [ ] Decide on EV charger — GivEnergy 7kW vs myenergi Zappi (Zappi + eddi is more integrated for hot water)
- [ ] Source myenergi eddi quote for hot water diversion (~£350–450 installed)
- [ ] Check planning — property is not listed, NE3 2DZ not in conservation area (verify with Newcastle City Council)
- [ ] Update financial model with actual installer quotes (replace £7,200 estimate in yellow cells of Excel model)
- [ ] Consider requesting updated Google Solar API imagery if 2022 satellite data feels outdated

---

## Suggested Next Prompts to Continue

- *"Can you update the financial model with these quotes: [paste installer quotes]"*
- *"Can you create a presentation summarising the project to show my family?"*
- *"Can you add a comparison of adding a battery now vs retrofitting in 2 years?"*
- *"Can you draft an email to send to the top 3 installers requesting quotes?"*
- *"Can you check if there are any current government grants for solar in the NE?"*

---

*Generated by Claude (Cowork) on 5 April 2026 using live Google Solar API data and Octopus Flux tariff rates provided by the user.*
