---
tags: [project, environment, water, database, northumbrian-water, EDM]
status: complete
priority: done
created: 2026-04-06
updated: 2026-04-07
---

# NW Consents Database

**Status:** ✅ Complete
**Related:** [[Claude Cowork Dashboard]] | [[Tyne CSO Storm Overflow Project]]
**Instructions files:** [[Instructions/EDM CLAUDE]] | [[Instructions/EDM PROJECT_STATUS]]
**Output file:** `~/Claude_projects/BWAC Summer matches/EDM/Consents/NW_consents.csv`
**Source:** `~/Claude_projects/BWAC Summer matches/EDM/Consents/Consented Discharges to Controlled Waters with Conditions.accdb` (481MB — excluded from git)

---

## INSTRUCTIONS — How to Use This Data

> *To resume: open the `~/EDM/` folder in Cowork and say: "Please read CLAUDE.md and help me work with the NW consents data."*

### What This Project Is

Converted a large Access database (481MB `.accdb` file) of EA water discharge consents into a usable CSV for cross-referencing with the Tyne CSO project. Extracted 5,645 unique Northumbrian Water records.

---

## Output File: `NW_consents.csv`

**Location:** `~/EDM/Consents/NW_consents.csv`

**Columns:**

| Column | Description | Example |
|--------|-------------|---------|
| Operator | Company name | "NORTHUMBRIAN WATER LIMITED" |
| Site_Name | Site name | "LEE (EMBLETON TERRACE) STW" |
| Permit_Code | Permit type code | "A2" |
| Permit_Type | Full description | "WwTW/Sewage Treatment Works (water company)" |
| NGR | National Grid Reference | "NZ0910098000" |
| Region | EA region | "North East" |
| Permit_Ref | Old EA consent number | "223/0223" |
| Receiving_Water | Watercourse name | "FOREST BURN", "WEAR", "KIELDER RESERVOIR" |

**Record counts:**

| Permit Type | Count |
|-------------|-------|
| WwTW / Sewage Treatment Works | 2,248 |
| CSO / Tank Overflow | 2,083 |
| Pumping Stations | 654 |
| Water Treatment Works | 131 |
| **Total** | **5,645** |

**Coverage:** 5,576 NE records + 68 other regions

---

## ⚠️ Important: Permit Reference Format

Permit references in this file are in the **old EA format** (e.g. `223/0223`). Modern EPR permits use a different format (e.g. `EPR/...` or `NP170559.001`).

If you need to cross-reference with modern permit data, you will need a lookup table to bridge the two systems. The EA maintains a public register — search at https://environment.data.gov.uk/public-register/view/search-water-discharges

---

## How This Feeds into the Tyne CSO Project

- Used to supply accurate NGR coordinates for CSO sites in `tyne-spill-map.html`
- 117 of 119 CSO sites use consent NGR as their location source (`ngr_source: 'consent'`)
- Cross-reference: `Receiving_Water` field can be used to identify which permits relate to Tyne catchment sites
- See [[Tyne CSO Storm Overflow Project]] for how this data is used in the dashboard
