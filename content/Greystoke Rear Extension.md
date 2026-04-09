---
tags: [project, property, greystoke, building, extension]
status: active
priority: high
created: 2026-04-06
updated: 2026-04-08
---

# Greystoke Rear Extension

**Status:** 🟢 Active
**Clients:** Russell & Sandra Thompson
**Address:** Greystoke, NE3 2DZ, Gosforth, Newcastle upon Tyne
**Project folder:** `~/Claude_projects/Extension/`
**Related:** [[Claude Cowork Dashboard]] | [[Solar Installation Greystoke]] | [[Home Assistant Config Review]]
**Instructions file:** [[Instructions/Extension INSTRUCTIONS]]

---

## Project Reference Documents

### In this vault
- [[Greystoke Extension - Instructions]] — full rebuild guide, dependencies, all commands, key decisions table, sync rules
- [[Greystoke Extension - Project Notes]] — current scope summary, file status, pending tasks, budget

> ⚠️ These vault copies are snapshots. The live versions are in the Extension folder — update the vault copies after significant changes.

### Actual project files (`~/Claude_projects/Extension/`)
- [INSTRUCTIONS.md](../Extension/INSTRUCTIONS.md)
- [PROJECT-NOTES.md](../Extension/PROJECT-NOTES.md)
- [design-brief.docx](../Extension/design-brief.docx)
- [architect-brief.docx](../Extension/architect-brief.docx)
- [cost-estimate.xlsx](../Extension/cost-estimate.xlsx)
- [planning-research.docx](../Extension/planning-research.docx)
- [newcastle-planning-research.xlsx](../Extension/newcastle-planning-research.xlsx)
- [gosforth-builders.xlsx](../Extension/gosforth-builders.xlsx)
- [monte-carlo-build-cost.html](../Extension/monte-carlo-build-cost.html)

---

## How to Resume in Cowork

1. Open Cowork and share the folder `~/Claude_projects/Extension/`
2. Say: *"Continue the Greystoke extension project — read INSTRUCTIONS.md and PROJECT-NOTES.md first"*
3. Claude will restore full context from those two files

**Dependencies (if session working folder is lost):**
```bash
mkdir extension-project && cd extension-project
npm init -y && npm install docx
pip install openpyxl numpy scipy --break-system-packages
```

---

## Scope Summary

### Extension 1 — Kitchen / Dining / Living
- 6100mm × 4000mm (~24.4 m²) new rear extension
- Existing kitchen opened into extension via structural beam
- Combined open-plan cooking, dining, living space
- Bifold/sliding doors to garden; roof lights; UFH; flat warm roof

### Extension 2 — Bedroom 1 + Ensuite
- 1828.8mm depth into rear garden; width TBC at survey (~11–15 m²)
- **Three structural openings**: (1) kitchen rear wall; (2) Bedroom 1 rear wall; (3) Ensuite rear wall
- Supporting pier/column at Ensuite/Bedroom 1 junction — SE to confirm
- Sliding door (~2m) on new south-facing wall
- Walk-in wardrobe: 3048mm × 1400mm new internal partition

### Bathrooms
- **Ensuite:** Wet room, extended footprint, double-sink vanity, Annapurna Negro 1200×600mm tiles, dual thermostatic shower, wall-hung WC concealed cistern
- **Family bathroom:** Full refurb to ensuite standard + bath
- **WC:** Modest like-for-like refurb, matching brand

### Services
| Service | Detail |
|---------|--------|
| HWC | Attic; 250–300L unvented twin-coil; G3 |
| ASHP | Design for, not install |
| Consumer unit | Garage SE corner |
| Solar diverter | Attic adjacent to HWC |
| Solar PV | Existing pitched roof only (not flat extension roof) |
| EV charging | 32A radial circuit; charger unit excluded |
| CAT6 | All habitable rooms; 2 points; star topology to garage rack |

### Lighting (Section 7.5 of design brief)
- LED throughout; dimmer-capable circuits in living spaces and bedrooms
- **Zone 2** — Kitchen worktop task lighting (under-cabinet strip, Ra90+)
- **Zone 3** — Kitchen island (pendants / directional, independent circuit)
- **Zone 4** — Dining table (pendants / directional, independent circuit)
- **Smart scenes** — Lounge + Bedroom 1: Zigbee smart dimmers, pre-set scenes
- **Protocol hierarchy:** Zigbee (1st) > Thread/Matter (2nd) > Wi-Fi (3rd) > Bluetooth (4th)
- **In-wall switches:** Shelly Dimmer 2 / Plus Dimmer (dimmer circuits); Shelly Plus 1PM or Sonoff ZBMINIL2 Zigbee (on/off)
- **Shelly requirements:** Detached switch mode; neutral wire at all smart switch positions; 35mm deep back boxes
- **Home Assistant** on garage rack — unified hub for Zigbee + Shelly Wi-Fi (local API, cloud disabled)

### Key Constraints
- ❌ No surface trunking anywhere — all services fully concealed
- ☀️ Solar PV on existing pitched roof only
- 🔥 Firing strips for flat roof falls (NOT tapered PIR)
- 🏠 Concealed box gutter behind garden parapet; downpipes on side elevations
- 🚪 Bedroom 1 sliding door on new south wall (not original rear wall)
- 🚿 Ensuite double-sink vanity in extended footprint

---

## Budget

| Item | Range (inc. VAT) |
|------|-----------------|
| Kitchen extension (~24.4 m²) | £54,000 – £75,000 |
| Bedroom 1 + Ensuite extension | £25,000 – £45,000 |
| Utility room conversion | £15,000 – £25,000 |
| Kitchen (units + appliances) | £15,000 – £30,000 |
| Structural works | £12,000 – £20,000 |
| Heating, HWC, ASHP prep | £9,500 – £17,000 |
| Electrical + EV + Solar infra | £9,300 – £16,500 |
| Lighting (LED, task, smart, external) | £8,000 – £16,000 |
| CAT6 data cabling + rack | £3,500 – £6,000 |
| Bathrooms (all three) | £28,000 – £50,000 |
| Windows (whole property) | £15,000 – £30,000 |
| External works | £8,000 – £15,000 |
| Professional fees (~12–14%) | £19,000 – £28,000 |
| Contingency (15%) | Allow 15% |
| **TOTAL INDICATIVE** | **£263,000 – £426,000** |

*Excludes: ASHP unit, solar PV panels/inverter, EV charger unit, decorative pendants.*

---

## Planning

- Both extensions likely **Permitted Development** (GPDO 2015 Schedule 2 Part 1)
- Kitchen extension at exactly 4000mm — at PD boundary; **LDC recommended**
- Pre-application advice from Newcastle City Council LPA advised
- Full Plans Building Regulations application required

---

## Next Steps

- [ ] Distribute `architect-brief.docx` to shortlisted architects for fee proposals
- [ ] Commission measured survey once architect appointed
- [ ] Rerun Monte Carlo simulation with v3 cost estimate ranges
- [ ] Confirm Shelly / Zigbee spec with electrician at detailed design stage
- [ ] Percolation test at survey stage (surface water drainage strategy)

---

## Document Sync Rule

> Whenever `design-brief.docx` is updated → also regenerate `architect-brief.docx`
> After editing cost estimate → run `recalc.py` immediately
> After significant changes → update vault copies of Instructions and Project Notes
