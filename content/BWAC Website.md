---
tags: [project, BWAC, website, HTML, STAX]
status: ongoing
priority: medium
created: 2026-04-06
updated: 2026-04-07
---

# BWAC Website

**Status:** 🟡 Ongoing
**Related:** [[Claude Cowork Dashboard]] | [[BWAC Landing Page and Logo]]
**Project folder:** `~/Claude_projects/BWAC Summer matches/` and `~/Downloads/BWAC/`
**Instructions file:** [[Instructions/BWAC COMPLETE_GUIDE]]
**Live site:** https://www.bwac.club

---

## INSTRUCTIONS — How to Resume This Project

> *To resume: open `bwac-website.html` in a new Cowork session, upload any relevant photos, then say: "Please continue building the BWAC website — read the BWAC Website note in my Obsidian vault for full context."*

### What This Project Is

A complete multi-page standalone HTML website for Big Waters Angling Club (bwac.club), styled after the STAX WordPress theme. The site is a **single HTML file** with JavaScript-powered page routing — no server, no CMS, no build step required.

### File Locations

All files must be kept in the **same folder**:

| File | Purpose |
|------|---------|
| `bwac-website.html` | Main website — open in Chrome or Edge |
| `high-stand-fishing.jpg` | Photo of High Stand fishery |
| `dissington_pond.jpg` | Photo of Dissington Pond |
| `BWAC-Waters.xlsx` | Admin spreadsheet template (also embedded in HTML as base64) |

### Pages

- **Home** — Hero, features strip, about preview, waters cards, fixtures preview, join CTA
- **About Us** — Club history, values, responsible angling policy
- **Our Waters** — Grid overview of all four venues
- **Water Detail** — Individual page per venue with map, species list, facilities
- **Events / Fixtures** — Winter 2025/26 match programme
- **Results** — Summer 2025 match results and league standings
- **Gallery** — Photo grid with hover overlays
- **Join Us** — Membership enquiry form
- **Admin** — Password-protected admin dashboard (password: `BWAC2026web`)

### Club Waters

| Water | Coordinates | Image |
|-------|-------------|-------|
| Big Waters | Not set (loads from bwac.club) | `bw1-3872x2592.jpg` from live site |
| High Stand | 54.842285983652715, -2.8061750884162566 | `high-stand-fishing.jpg` |
| Dissington Pond | 55.05348267662302, -1.7681904702706008 | `dissington_pond.jpg` |
| Marden Quarry | Not set | Unsplash placeholder |

### Admin Panel

- **Access:** Click the ⚙ button in the top-right nav
- **Password:** `BWAC2026web`
- **Tabs:** Our Waters, Fixtures, Results, Upload Spreadsheet

#### Spreadsheet Upload Column Format (Waters sheet)

| Col | Field | Notes |
|-----|-------|-------|
| A | ID | Unique key, lowercase, no spaces e.g. `bigwaters` |
| B | Name | Display name |
| C | Type | e.g. `Club Flagship Water` |
| D | Image File | Filename or full URL |
| E | Latitude | Decimal degrees |
| F | Longitude | Decimal degrees (negative = West) |
| G | Pegs | e.g. `40+` |
| H | Species | Comma-separated |
| I | Facilities | Pipe `|` separated |
| J | Description | Plain text |
| K | Status | Open / Closed / Seasonal |

### Design Spec

- **Style:** STAX WordPress theme inspired
- **Fonts:** Playfair Display (headings), DM Sans (body), Bebas Neue (display labels) — Google Fonts
- **Palette:** Dark green `#1a2e1a`, gold `#b8922a`, white background
- **Responsive:** Breakpoints at 1100px, 900px, 768px, 480px. Hamburger menu on mobile.

### Key Technical Notes

- **Single HTML file** — all CSS and JS inline, no build step, no dependencies
- **Page routing** — `navTo(id)` hides/shows `<div class="page" id="page-{id}">` elements
- **Water detail** — `showWater(id)` populates a shared detail template from `watersData` object in JS
- **Maps** — OpenStreetMap iframe embed, only shown for waters with coordinates set
- **Spreadsheet download** — XLSX template embedded as base64 inside HTML (works without a server)

### Known Issues (All Resolved)

- Dropdown links not firing — `document.addEventListener('click')` was closing menu before `onclick` ran → fixed with `closeDropdowns()` called first on each link
- Admin page not opening — `adminAuthed` was declared after `navTo()` referenced it → moved declarations to top of script
- `closeDropdowns` not defined error → placed as very first function definition in `<script>`
- Spreadsheet download link broke as local file → fixed by embedding XLSX as base64 with JS blob download

### BWAC Club Management System (Google Maps Version)

A separate version of the site with Google Maps integration lives at `~/Desktop/BWAC claude/big-waters-complete.html` and comes with:
- `venues_database.xlsx` — venues with GPS coordinates and facilities
- `events_database.xlsx` — events calendar and booking tracking
- `membership_database.xlsx` — membership tiers and member records

Venue maps are generated automatically from GPS coordinates in the spreadsheet. Events link to venues by exact name match.

---

## Outstanding / Next Session Ideas

- [ ] Add photos for Big Waters and Marden Quarry
- [ ] Add coordinates for Marden Quarry and Big Waters
- [ ] Populate real match results as they happen
- [ ] Add a Members' section or news/updates page
- [ ] Host on Netlify (free) so members can access online
- [ ] Build Exchange Tickets page (listed in original nav but not built)
- [ ] Tyne Anglers Alliance page

---

## Original Site Reference

- **Live site:** https://www.bwac.club
- **Emblem image:** `https://www.bwac.club/assets/images/emblem-1-2412x2340.jpg`
- **Lake photo:** `https://www.bwac.club/assets/images/bw1-3872x2592.jpg`
