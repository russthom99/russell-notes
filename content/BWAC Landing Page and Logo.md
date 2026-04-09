---
tags: [project, BWAC, website, HTML, logo, SVG]
status: ongoing
priority: medium
created: 2026-04-06
updated: 2026-04-07
---

# BWAC Landing Page & Logo

**Status:** 🟡 Ongoing
**Related:** [[Claude Cowork Dashboard]] | [[BWAC Website]]
**File:** `bwac-landing-page.html` (in session outputs)

---

## INSTRUCTIONS — How to Resume This Project

> *To resume: upload `bwac-landing-page.html` to a new Cowork session and say: "Please continue building the BWAC landing page — read the BWAC Landing Page note in my Obsidian vault for context."*

### What This Project Is

A standalone HTML landing page for Big Waters Angling Club, featuring a fully custom inline SVG recreation of the club's circular carp logo. The page uses the club's brand identity and can be used as a splash/landing page or deployed standalone.

---

## SVG Logo Specification

The logo was recreated as a pure inline SVG from a scanned club badge image. All logo elements are described below so it can be precisely recreated or modified.

### Logo Structure

```
Outer ring (thick border circle)
Inner ring (thinner, slightly smaller)
  ├── Text arc (top): "B · W · A · C" — curved along outer ring
  ├── Text arc (bottom): "Big Waters Angling Club" — curved along inner ring
  └── Central illustration:
        ├── Carp fish (main subject, facing right)
        │     ├── Body with scales (overlapping circle pattern)
        │     ├── Dorsal fin (spiky, top)
        │     ├── Tail fin (forked, right side)
        │     ├── Pectoral fin (smaller, left side)
        │     └── Eye
        └── Water waves (3–4 curved lines, lower third)
```

### Colour Scheme

| Element | Colour |
|---------|--------|
| Logo foreground (rings, fish, text) | Brand teal / dark teal — approx `#1a5c5c` or `#0d4f4f` |
| Background | White / transparent |
| Watermark version | Same teal at 4.5% opacity |

### SVG Text Arc Technique

```html
<!-- Top arc: "B·W·A·C" -->
<path id="topArc" d="M cx,cy m -r,0 a r,r 0 1,1 2r,0" fill="none"/>
<text><textPath href="#topArc" startOffset="25%">B · W · A · C</textPath></text>

<!-- Bottom arc: "Big Waters Angling Club" -->
<path id="bottomArc" d="M cx,cy m -r,0 a r,r 0 1,0 2r,0" fill="none"/>
<text><textPath href="#bottomArc" startOffset="10%">Big Waters Angling Club</textPath></text>
```

---

## Page Structure

### Nav Header
- BWAC crest (SVG logo, ~48px height) on the left
- Club name text next to it
- Navigation links on the right

### Hero Section
- Full-width background (brand teal or fishing photo)
- Large heading text
- BWAC logo as **watermark** — centred, 4.5% opacity, same brand teal

### Footer
- Small inverted version of the logo (white on dark background)
- Footer text below

---

## Colour Palette

| Use | Value |
|-----|-------|
| Primary brand teal | `#1a5c5c` (approximate — verify from original logo scan) |
| Gold accent | `#b8922a` (matches BWAC Website palette) |
| Text dark | `#1a2e1a` |
| Background | White `#ffffff` |

---

## Next Steps

- [ ] Swap inline SVG logo for actual scanned PNG/JPG once a clean scan is available
  - Emblem image: `https://www.bwac.club/assets/images/emblem-1-2412x2340.jpg`
- [ ] Integrate this landing page into the full [[BWAC Website]]
- [ ] Add content sections (about the club, how to join, waters)
- [ ] Deploy to Netlify as a standalone page or redirect from existing domain
