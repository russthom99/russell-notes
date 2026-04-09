# Greystoke Extension Project — Notes & Status
**Clients:** Russell & Sandra Thompson
**Address:** Greystoke, NE3 2DZ, Gosforth, Newcastle upon Tyne
**Project folder:** `~/Claude_projects/Extension/`
**Last updated:** April 2026

---

## Project Files

| File | Description | Status |
|------|-------------|--------|
| `design-brief.docx` | Full design brief (Rev 2) — primary reference document | ✅ Current |
| `architect-brief.docx` | Condensed client requirements summary for architect engagement | ✅ Current |
| `cost-estimate.xlsx` | 3-sheet cost estimate at NE regional rates (BCIS ~0.90) | ✅ Current |
| `planning-research.docx` | Newcastle planning applications research + architect contacts | ✅ Current |
| `newcastle-planning-research.xlsx` | 8 planning applications + top 15 architects (NE3 highlighted) | ✅ Current |
| `gosforth-builders.xlsx` | 14 contractors + accreditations guide + scorecard | ✅ Current |
| `monte-carlo-build-cost.html` | 1,000-run Monte Carlo simulation | ⚠️ Uses pre-v3 cost ranges — needs rerun |
| `floor-plan.html` | SVG floor plan | ⚠️ Parked — still shows old 5019.6mm layout |
| `Plan Extension_01.pdf` | Original client sketch (6100mm kitchen extension) | Reference |
| `Plan Extension_02.pdf` | Updated client sketch (adds Bedroom 1 + Ensuite extension) | Reference |

---

## Source Scripts (in session working folder)

All generative scripts live at:
`/sessions/exciting-fervent-newton/extension-project/`

| Script | Output | Command |
|--------|--------|---------|
| `design-brief-v3.js` | `design-brief.docx` | `node design-brief-v3.js` |
| `architect-brief.js` | `architect-brief.docx` | `node architect-brief.js` |
| `cost-estimate-v3.py` | `cost-estimate.xlsx` | `python cost-estimate-v3.py` |
| `planning-research-v2.js` | `planning-research.docx` | `node planning-research-v2.js` |

> **Important:** After running `cost-estimate-v3.py`, also run:
> `python /sessions/exciting-fervent-newton/mnt/.claude/skills/xlsx/scripts/recalc.py /sessions/exciting-fervent-newton/mnt/Extension/cost-estimate.xlsx 30`

> **Important:** When the design brief is updated, also re-run `architect-brief.js` to keep the two documents in sync.

---

## Project Scope Summary

### Extension 1 — Kitchen / Dining / Living
- **Size:** 6100mm wide × 4000mm deep (~24.4 m²)
- Existing kitchen opened into new extension via structural beam
- Bifold/sliding glazed doors to garden (south elevation)
- Roof lights; UFH; flat warm roof
- Combined open-plan cooking, dining, living space

### Extension 2 — Bedroom 1 + Ensuite
- **Size:** 1828.8mm depth; width TBC at survey (~11–15 m²)
- Two separate structural openings in existing rear wall (not one single beam)
- Supporting pier/column at Ensuite/Bedroom 1 wall junction — SE to confirm form
- Sliding door (~2m aluminium) on new south-facing wall of Bedroom 1 extension
- Walk-in wardrobe: 3048mm × 1400mm new internal partition

### Utility Room
- Existing breakfast area (2819 × 3648mm, ~10 m²) repurposed
- Existing garden doors removed; new opening window installed
- Concealed pocket/cavity sliding door to kitchen (no surface track)

### Bathrooms
- **Ensuite (Bedroom 1):** Wet room across extended footprint. Flush-to-floor tray. Annapurna Negro 1200×600mm tiles floor & walls. Dual thermostatic shower (rain head + handset, controls outside wet zone). Double-sink vanity (two wall-hung basins). Wall-hung WC, concealed cistern. Heated towel rail.
- **Family bathroom:** Full refurb to ensuite standard. Bath + over-bath thermostatic shower. Matching large-format tiles. Wall-hung WC. New basin.
- **WC:** Modest like-for-like refurb. New basin + wall-hung WC to match ensuite/bathroom brand.

### Services
- **Heating:** Wet UFH to new extension (45°C max flow for ASHP compatibility); boiler check; UFH manifold in utility room
- **Hot water:** New unvented HWC, 250–300L, twin-coil, ASHP-compatible — in **attic/roof space**; G3 installation
- **ASHP:** Design for, not install — spare cable, capped pipework, external space reserved
- **Consumer unit:** New 18-way CU — **garage SE corner**; Part P certification
- **Solar diverter** (Eddi/iBoost): in **attic adjacent to HWC**; circuit from CU
- **Solar PV:** Infrastructure conduit only — on **existing pitched roof only** (NOT flat extension roof)
- **EV charging:** Dedicated 32A radial from CU; charger unit excluded

### Data Infrastructure
- CAT6 star topology to all habitable rooms (bathrooms/WCs excluded)
- 2 data points per room; home-run to server rack in **garage**
- ISO/IEC 11801, T568B, Fluke DSX certification on completion
- No surface trunking anywhere on the property

### Windows
- Whole-property replacement; target U-value ≤ 1.0 W/m²K
- FENSA/CERTASS certified; thermally broken aluminium or uPVC; triple glazed preferred

### Flat Roof Detailing (Key Specification Points)
- All drainage directed to garden (south) elevation only
- Concealed box gutter behind parapet — invisible from ground level
- Falls achieved using **firing strips** (min 1:80) — NOT tapered PIR insulation
- Downpipes on side elevations (visible acceptable)
- Flat/pitched junction: 150mm min upstand, Code 5 lead flashing, insulated cavity closer, VCL sealed at upstand, psi-value calculation for SAP, joist hangers not built-in pockets, manufacturer's approved detail
- Surface water drainage strategy: architect/drainage engineer to determine per prevailing regulations at time of design (incl. SuDS); percolation testing at survey stage

---

## Key Design Decisions & Constraints

- **No surface trunking** anywhere — all cabling, pipework, services fully concealed
- **Solar PV on existing pitched roof only** — not flat extension roof
- **HWC in attic**, CU in garage SE corner, solar diverter in attic next to HWC
- **Bedroom 1 sliding door on new south wall** (not original rear wall)
- Two structural openings for Bedroom 1/Ensuite extension (not one long beam)
- **Double sink** in enlarged ensuite
- Utility room: opening window only (garden doors removed, no replacement door)

---

## Planning Position
- Both extensions likely Permitted Development (GPDO 2015 Schedule 2 Part 1)
- Kitchen extension at exactly 4000mm — at PD boundary; LDC (£120) strongly recommended
- Pre-application advice from Newcastle City Council LPA advised
- Full Plans Building Regulations application required

---

## Budget Summary
| Item | Range (inc. VAT) |
|------|-----------------|
| Kitchen/dining extension (~24.4 m²) | £54,000 – £75,000 |
| Bedroom 1 + Ensuite extension (~11–15 m²) | £25,000 – £45,000 |
| Utility room conversion | £15,000 – £25,000 |
| Kitchen (units + appliances) | £15,000 – £30,000 |
| Structural works | £12,000 – £20,000 |
| Heating, HWC, ASHP prep | £9,500 – £17,000 |
| Electrical + EV + Solar infra | £9,300 – £16,500 |
| CAT6 data cabling | £3,500 – £6,000 |
| Bathrooms (ensuite + family + WC) | £28,000 – £50,000 |
| Windows (whole property) | £15,000 – £30,000 |
| External works | £8,000 – £15,000 |
| Professional fees (~12–14%) | £19,000 – £28,000 |
| Contingency (15%) | Allow 15% |
| **TOTAL INDICATIVE** | **£255,000 – £410,000** |
Excludes: ASHP unit, solar PV panels/inverter, EV charger unit.

---

## Pending / Future Tasks

- [ ] **Monte Carlo rerun** — re-run `monte-carlo-build-cost.html` with v3 cost estimate ranges once cost estimate is confirmed
- [ ] **Floor plan** — `floor-plan.html` is parked; still shows old 5019.6mm layout. Full redraw required to show Plan_Extension_02 layout (both extensions, all rooms, utility room window, Bedroom 1 walk-in wardrobe). User instruction: do not recreate unless explicitly asked.
- [ ] **Measured survey** — essential next step before detailed design
- [ ] **Architect appointment** — architect-brief.docx ready for distribution
- [ ] **Update PROJECT-NOTES.md budget** — lighting line added (£8k–£16k); total now £263k–£426k

---

## Document Sync Rule
> Whenever `design-brief.docx` is updated, `architect-brief.docx` must also be regenerated to stay in sync. Run both scripts together.
