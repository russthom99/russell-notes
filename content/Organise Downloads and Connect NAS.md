---
tags: [project, NAS, terramaster, files, organisation, downloads]
status: paused
priority: medium
created: 2026-04-06
updated: 2026-04-07
---

# Organise Downloads & Connect NAS

**Status:** 🟡 Paused
**Related:** [[Claude Cowork Dashboard]] | [[Network Share and File Organisation Scripts]]
**Instructions file:** [[Instructions/Downloads Cleanup Guide]]
**TerraMaster NAS:** http://192.168.5.109

---

## INSTRUCTIONS — How to Resume This Project

> *To resume: mount the NAS in Finder (⌘K → `smb://192.168.5.109`), then open it in Cowork.*

### How to Mount NAS in Finder
1. Open Finder and press **⌘K**
2. Type: `smb://192.168.5.109`
3. Click Connect
4. Enter TerraMaster username and password
5. NAS appears under **Locations** in Finder sidebar
6. In Cowork, use the folder picker to navigate to `/Volumes/` to select the NAS share

---

## Downloads Cleanup Plan

A full cleanup guide was created and saved to `~/Downloads/_Archive/DOWNLOADS_CLEANUP_GUIDE.md`. Summary below.

### Safe to Delete Immediately (~47 files)

**Old BWAC website versions** — delete all of these, keep only:
- `index.html` (most recent, ready for Netlify)
- `bwac-matches-2026.html` (backup)

Files to delete:
```
angling-club-complete.html (and _1 through _10)
angling-club-design-1.html through design-3.html (all variants)
angling-club-with-admin.html
big-waters-angling-club.html
big-waters-club-booking.html
bigwaters-updated.jsx (and _1, _2)
bwac-matches-2026_1.html through _10.html
wc-frame-connector-kit.html
```

**Old venue spreadsheets** — delete `venues.xlsx` through `venues_5.xlsx` and `venues_template.xlsx`. Keep: `venues_6.xlsx`

**Old event spreadsheets** — delete `events.xlsx` through `events_4.xlsx`. Keep: `events_5.xlsx`

**Old Bambu Studio installers** — delete v02.03.x and v02.04.x. Keep: `v02.05.00.66`

### Delete After Confirming Already Installed
```
Claude.dmg, Docker.dmg, Fusion Client Downloader.dmg
googlechrome.dmg, LocalAI.dmg, Ollama.dmg
Microsoft_365_and_Office_16.101.25091314_BusinessPro_Installer.pkg
Microsoft_Office_LTSC_2024.pkg, node-v24.13.1.pkg
TNAS PC-amd64-5.2.325.pkg, Visual Studio Code.app
Wondershare_Filmora_Installer.dmg
```

### Review These (duplicates)
```
AMS 2 Pro Funnel Savers - Dual Color - 28LH(2).3mf
AMS_disconnect_tool-plain(2).3mf
AMS2PRO_Robust_Desiccant_Box_2025-08-15(2).3mf
Deeplee 199mm flat(2).3mf, (3).3mf
FireHD8StandBF3D(2).3mf
V2(4).3mf
w1_d0.5(2).3mf
```

### Folder Structure to Create

After deleting, organise what's left into:
```
~/Downloads/3D Printing/      — all .3mf and .stl files
~/Downloads/Documents/        — PDFs, docs, COMPLETE_GUIDE.md
~/Downloads/Spreadsheets/     — venues_6.xlsx, events_5.xlsx, bank CSVs
~/Downloads/Web Projects/     — index.html, bwac-matches-2026.html, YAML/CFG files
~/Downloads/Images/           — .jpg, .png, .avif, .svg files
```

### Quick Delete (Terminal — review first!)
```bash
cd ~/Downloads

# Delete old BWAC website versions
rm -f angling-club-*.html big-waters-*.html bigwaters-*.jsx bwac-matches-2026_*.html wc-frame-connector-kit.html

# Delete old spreadsheet versions
rm -f venues.xlsx venues_[1-5].xlsx venues_template.xlsx events.xlsx events_[1-4].xlsx

# Delete old Bambu Studio installers
rm -f Bambu_Studio_mac-v02.03.* Bambu_Studio_mac-v02.04.*
```

---

## Next Steps

- [ ] Mount NAS in Finder and verify it connects at `smb://192.168.5.109`
- [ ] Review cleanup guide and delete old BWAC website versions
- [ ] Delete old venue/event spreadsheet versions (keep latest)
- [ ] Create folder structure and move files
- [ ] Run the photo duplicate finder via [[Network Share and File Organisation Scripts]]
