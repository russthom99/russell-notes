# BWAC Website Project

**Project:** Big Waters Angling Club — Multi-page Club Website
**Status:** Paused — ready to resume
**Last session:** April 2026

---

## Overview

Built a complete multi-page standalone HTML website for Big Waters Angling Club (bwac.club), styled after the STAX WordPress theme. The site is a single HTML file with JavaScript-powered page routing — no server or CMS required.

---

## Files

All files must be kept in the **same folder** for the site to work correctly.

| File | Purpose |
|------|---------|
| `bwac-website.html` | The main website — open in Chrome or Edge |
| `high-stand-fishing.jpg` | Photo of High Stand fishery |
| `dissington_pond.jpg` | Photo of Dissington Pond |
| `BWAC-Waters.xlsx` | Admin spreadsheet template (also embedded in HTML) |

---

## Pages

- **Home** — Hero, features strip, about preview, waters cards, fixtures preview, join CTA
- **About Us** — Club history, values, responsible angling policy
- **Our Waters** — Grid overview of all four venues
- **Water Detail** — Individual page per venue with map, species list, facilities
- **Events / Fixtures** — Winter 2025/26 match programme
- **Results** — Summer 2025 match results and league standings
- **Gallery** — Photo grid with hover overlays
- **Join Us** — Membership enquiry form
- **Admin** — Password-protected admin dashboard

---

## Club Waters

| Water | Coordinates | Image |
|-------|-------------|-------|
| Big Waters | Not set (loads from bwac.club) | `bw1-3872x2592.jpg` from live site |
| High Stand | 54.842285983652715, -2.8061750884162566 | `high-stand-fishing.jpg` |
| Dissington Pond | 55.05348267662302, -1.7681904702706008 | `dissington_pond.jpg` |
| Marden Quarry | Not set | Unsplash placeholder |

Waters with coordinates show an embedded OpenStreetMap with a Get Directions link.

---

## Admin Panel

- **Access:** Click the ⚙ button in the top-right of the nav bar
- **Password:** `BWAC2026web`
- **Tabs:**
  - **Our Waters** — Edit any water's name, type, image, coordinates, species, facilities
  - **Fixtures** — Inline-editable fixtures table, add/remove rows
  - **Results** — Match results management
  - **Upload Spreadsheet** — Upload `BWAC-Waters.xlsx` to bulk-update all water data

### Spreadsheet Upload
The admin panel accepts `.xlsx`, `.xls`, or `.csv`. It parses the file client-side using SheetJS — no server needed.

#### Column Format (Waters sheet)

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
| I | Facilities | Pipe `\|` separated |
| J | Description | Plain text |
| K | Status | Open / Closed / Seasonal |

---

## Design

- **Style:** STAX WordPress theme inspired — bold Playfair Display headings, clean white background, dark green (`#1a2e1a`) and gold (`#b8922a`) palette
- **Fonts:** Playfair Display (headings), DM Sans (body), Bebas Neue (display labels) — all via Google Fonts
- **Images:** Real photos from `bwac.club` loaded directly, plus uploaded member photos
- **Responsive:** Breakpoints at 1100px, 900px, 768px, 480px. Hamburger menu on mobile.

---

## Key Technical Notes

- **Single HTML file** — all CSS and JS inline, no build step, no dependencies to install
- **Page routing** — `navTo(id)` hides/shows `<div class="page" id="page-{id}">` elements
- **Water detail** — `showWater(id)` populates a shared detail template from the `watersData` object in JS
- **Maps** — OpenStreetMap iframe embed, only shown for waters with coordinates set
- **Spreadsheet download** — The XLSX template is embedded as base64 inside the HTML so it works without a server
- **No `window.navTo` override** — earlier versions had a broken function override pattern; this was removed and replaced with a single unified `navTo()` function

### Known Issues Resolved
- Dropdown links were not firing due to `document.addEventListener('click')` closing the menu before the `onclick` ran → fixed with `closeDropdowns()` called first on each link
- Admin page was not opening because `adminAuthed` was declared after `navTo()` referenced it → fixed by moving declarations to top of script
- `closeDropdowns` was not defined error in Claude preview pane → fixed by placing the function as the very first definition in the `<script>` block
- Spreadsheet download link broke when opening as a local file → fixed by embedding XLSX as base64 and using a JS blob download

---

## To Resume

1. Upload `bwac-website.html` to a new Claude conversation
2. Upload any relevant photos (`high-stand-fishing.jpg`, `dissington_pond.jpg`)
3. Reference this note for context

### Outstanding / Ideas for Next Session

- [ ] Add photos for Big Waters and Marden Quarry
- [ ] Add coordinates for Marden Quarry
- [ ] Add coordinates for Big Waters
- [ ] Populate real match results as they happen
- [ ] Add a Members' section or news/updates page
- [ ] Consider hosting on Netlify (free) so members can access online
- [ ] Exchange Tickets page (currently listed in original nav but not built)
- [ ] Tyne Anglers Alliance page

---

## Original Site Reference

- **Live site:** https://www.bwac.club
- **Emblem image:** `https://www.bwac.club/assets/images/emblem-1-2412x2340.jpg`
- **Lake photo:** `https://www.bwac.club/assets/images/bw1-3872x2592.jpg`
