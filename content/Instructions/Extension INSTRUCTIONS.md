# Greystoke Extension Project — Rebuild Instructions
**Clients:** Russell & Sandra Thompson
**Address:** Greystoke, NE3 2DZ, Gosforth, Newcastle upon Tyne
**Last updated:** April 2026

This file explains how to recreate the full project document set from scratch should the working session be lost. All generative scripts are self-contained and can be rerun in order to rebuild every output file.

---

## 1. Folder Structure

The project has two locations:

### User folder (persists on your computer — save everything here)
Full path: `~/Claude_projects/Extension/`
```
Extension/
├── INSTRUCTIONS.md                   ← this file
├── PROJECT-NOTES.md                  ← project status and scope summary
├── design-brief.docx                 ← full design brief (primary document)
├── architect-brief.docx              ← condensed summary for architect engagement
├── cost-estimate.xlsx                ← 3-sheet cost estimate
├── planning-research.docx            ← planning research report
├── newcastle-planning-research.xlsx  ← planning applications + architects spreadsheet
├── gosforth-builders.xlsx            ← contractors + accreditations + scorecard
├── monte-carlo-build-cost.html       ← 1,000-run Monte Carlo simulation
├── floor-plan.html                   ← SVG floor plan (parked — old layout)
├── Plan Extension_01.pdf             ← original client sketch
├── Plan Extension_02.pdf             ← updated client sketch (Bedroom 1 extension)
└── Extension plan.pdf                ← early reference sketch
```

### Session working folder (Claude recreates this each session — temporary)
```
extension-project/
├── package.json                      ← Node.js project (docx ^9.6.1)
├── node_modules/                     ← installed by: npm install docx
├── design-brief-v3.js               ← generates design-brief.docx
├── architect-brief.js                ← generates architect-brief.docx
├── cost-estimate-v3.py               ← generates cost-estimate.xlsx
├── planning-research-v2.js           ← generates planning-research.docx
└── monte_carlo.py                    ← Monte Carlo source (outputs mc_results.json)
```

> **Note:** The session working folder is temporary and does not persist between sessions. The scripts need to be recreated or restored from the session transcript if lost. The `.docx`, `.xlsx`, and `.html` files in your Extension folder are the persistent deliverables — keep those backed up.

---

## 2. Dependencies

### Node.js (for .docx generation)
- **Runtime:** Node.js v22+ (pre-installed in Claude sessions)
- **Package:** `docx` ^9.6.1

To set up a new Node.js project from scratch:
```bash
mkdir extension-project && cd extension-project
npm init -y
npm install docx
```

### Python (for .xlsx generation)
- **Runtime:** Python 3.10+
- **Packages:** openpyxl 3.1.5, numpy 2.2+, scipy 1.15+

```bash
pip install openpyxl numpy scipy --break-system-packages
```

---

## 3. Generating Each Document

Run all commands from inside the `extension-project/` working directory.

### 3.1 Design Brief (`design-brief.docx`)
```bash
node design-brief-v3.js
```
Output: `Extension/design-brief.docx`

**Source:** `design-brief-v3.js`
**Revision:** Rev 2, April 2026
**Sections:** 15 sections — scope (both extensions, bathrooms, structural), heating & HWC, electrical (incl. Section 7.5 lighting with Shelly/Zigbee), CAT6 data, windows, room schedule, materials, services summary, programme, budget.

> ⚠️ Whenever this is updated, also regenerate `architect-brief.docx` (see 3.2).

---

### 3.2 Architect Brief (`architect-brief.docx`)
```bash
node architect-brief.js
```
Output: `Extension/architect-brief.docx`

**Source:** `architect-brief.js`
**Purpose:** Condensed 7-section client requirements summary for architect/designer engagement. Derived from the design brief — must stay in sync.
**Sections:** The Project, Scope of Works, Key Client Requirements, Planning Position, Indicative Budget, Programme, What We Are Looking For.

> ⚠️ Must be regenerated every time `design-brief-v3.js` is updated.

---

### 3.3 Cost Estimate (`cost-estimate.xlsx`)
```bash
python cost-estimate-v3.py
```
Then immediately run the formula recalculator:
```bash
python /sessions/<id>/mnt/.claude/skills/xlsx/scripts/recalc.py \
  /path/to/Extension/cost-estimate.xlsx 30
```

Output: `Extension/cost-estimate.xlsx`

**Source:** `cost-estimate-v3.py`
**Revision:** Rev 3, April 2026 — NE regional rates (BCIS ~0.90)
**Sheets:**
- Sheet 1 — Summary (18 cost sections, Low/Mid/High, VAT, fees, contingency, grand total)
- Sheet 2 — Detailed Breakdown (16 sections, qty/unit/rate/total formulas)
- Sheet 3 — Assumptions (20 rows documenting all rate basis decisions)

**Key rates:** Extension ~£2,000–£3,000/m² ex VAT NE; large-format tiles £155–165/m²; wall-hung WC+cistern £1,300–1,400; HWC supply + G3 install ~£4,400.
**Exclusions:** ASHP unit, solar PV panels/inverter, EV charger unit, decorative pendants.

---

### 3.4 Planning Research (`planning-research.docx`)
```bash
node planning-research-v2.js
```
Output: `Extension/planning-research.docx`

**Contents:** Newcastle City Council planning context, GPDO 2015 PD rules, 8 local applications (NE3 2DZ 2-mile radius), top 15 architects in Gosforth/Newcastle area.

---

### 3.5 Monte Carlo Simulation (`monte-carlo-build-cost.html`)
The HTML file is self-contained — open directly in a browser. It runs in-browser using Plotly.

> ⚠️ Current file uses **pre-v3 cost ranges** — needs rerunning with updated ranges from `cost-estimate-v3.py` once confirmed.

Last results (pre-v3): P10=£256,509 | P50=£272,716 | P90=£289,481 | Std dev=£13,005

Python source (`monte_carlo.py`) uses numpy triangular distributions + scipy.stats.spearmanr for tornado chart.

---

### 3.6 Static Spreadsheets (no regeneration script)

`newcastle-planning-research.xlsx` and `gosforth-builders.xlsx` were built interactively — no script. Back these up separately.

- `newcastle-planning-research.xlsx` — 2 sheets: 8 planning applications + top 15 architects (NE3 firms green)
- `gosforth-builders.xlsx` — 3 sheets: 14 contractors (NE3 highlighted), accreditations guide, contractor scorecard with dropdown scoring

---

## 4. Key Design Decisions (Quick Reference)

| Decision | Detail |
|----------|--------|
| Extension 1 | Kitchen/dining/living: 6100mm × 4000mm (~24.4 m²) |
| Extension 2 | Bedroom 1 + Ensuite: 1828.8mm depth; width TBC at survey (~11–15 m²) |
| Structural openings | THREE beams: (1) kitchen rear wall; (2) Bedroom 1 rear wall; (3) Ensuite rear wall. Supporting pier/column at Ensuite/Bedroom 1 junction — SE to confirm form |
| Sliding door | Bedroom 1: ~2m aluminium on NEW south wall of extension (not original rear wall) |
| Walk-in wardrobe | 3048mm × 1400mm new internal partition in Bedroom 1 extension |
| Ensuite | Wet room, extended footprint, DOUBLE SINK vanity, Annapurna Negro 1200×600mm tiles |
| HWC | Attic/roof space; 250–300L twin-coil unvented; G3 installation |
| Consumer unit | Garage SE corner |
| Solar diverter | Attic adjacent to HWC; circuit from CU |
| Solar PV | Existing pitched roof ONLY — NOT flat extension roof |
| Flat roof drainage | Garden (south) elevation only; concealed box gutter behind parapet; firing strips for falls min 1:80 (NOT tapered PIR); downpipes on side elevations |
| Flat/pitched junction | 150mm min upstand; Code 5 lead flashing; insulated cavity closer; VCL sealed at upstand; psi-value for SAP; joist hangers not built-in pockets; manufacturer's detail required; photographic record before concealment |
| No surface trunking | Absolute — all services fully concealed everywhere in property |
| CAT6 | All habitable rooms (bathrooms excluded); 2 points; star topology to garage rack; Fluke DSX certification |
| Lighting — task | Kitchen worktop (Zone 2), island (Zone 3), dining (Zone 4) — independent dimmable circuits |
| Lighting — smart | Lounge + Bedroom 1: smart scene lighting with pre-set scenes |
| Smart protocol | Zigbee (1st) > Thread/Matter (2nd) > Wi-Fi (3rd) > Bluetooth (4th) |
| In-wall switching | Shelly Dimmer 2 / Plus Dimmer for dimmer circuits; Shelly Plus 1PM or Sonoff ZBMINIL2 (Zigbee) for on/off |
| Shelly wiring | Detached switch mode; neutral wire at ALL smart switch positions; 35mm deep back boxes required |
| Home Assistant | Unified hub on garage rack; controls Zigbee (USB dongle) + Shelly Wi-Fi (local API only — cloud disabled) |
| Windows | Whole property replacement; target U ≤ 1.0 W/m²K; FENSA/CERTASS; triple glazed preferred |
| Utility room | Opening window only (existing garden doors removed, not replaced); concealed pocket/cavity sliding door to kitchen |

---

## 5. Sync Rules

| Trigger | Action required |
|---------|----------------|
| `design-brief-v3.js` updated | Also run `architect-brief.js` immediately after |
| `cost-estimate-v3.py` updated | Run `recalc.py` immediately after |
| Any scope change agreed | Update `design-brief-v3.js` → `architect-brief.js` → `cost-estimate-v3.py` → `PROJECT-NOTES.md` → `INSTRUCTIONS.md` |

---

## 6. Resuming in a New Session

If starting a fresh Claude session:

1. Mount/share your Extension folder when prompted — it is at `~/Claude_projects/Extension/`
2. Tell Claude: *"Continue the Greystoke extension project — read INSTRUCTIONS.md and PROJECT-NOTES.md first"*
3. Claude will read both files to restore full context
4. If the session working folder scripts are missing, Claude can recreate them from the session transcript or from scratch based on the design decisions in this file

To reinstall dependencies if needed:
```bash
mkdir extension-project && cd extension-project
npm init -y && npm install docx
pip install openpyxl numpy scipy --break-system-packages
```

---

## 7. Current Budget Summary

| Item | Range (inc. VAT) |
|------|-----------------|
| Kitchen extension (~24.4 m²) | £54,000 – £75,000 |
| Bedroom 1 + Ensuite extension (~11–15 m²) | £25,000 – £45,000 |
| Utility room conversion (~10 m²) | £15,000 – £25,000 |
| New kitchen (units + appliances) | £15,000 – £30,000 |
| Structural works (3 beams + pier) | £12,000 – £20,000 |
| Heating, HWC, ASHP prep | £9,500 – £17,000 |
| Electrical + EV circuit + solar infra | £9,300 – £16,500 |
| Lighting (LED, task zones, smart, external) | £8,000 – £16,000 |
| CAT6 data cabling + rack | £3,500 – £6,000 |
| Bathrooms — ensuite, family, WC | £28,000 – £50,000 |
| Windows (whole property) | £15,000 – £30,000 |
| External works (terrace, garden, lighting) | £8,000 – £15,000 |
| Professional fees (~12–14%) | £19,000 – £28,000 |
| Contingency (15%) | Allow 15% of construction cost |
| **TOTAL INDICATIVE** | **£263,000 – £426,000** |

Excludes: ASHP unit, solar PV panels/inverter, EV charger unit, decorative pendants.
Subject to measured survey — all dimensions and areas indicative.
