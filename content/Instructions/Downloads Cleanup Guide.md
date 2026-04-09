# Downloads Folder Cleanup Guide

**Total files:** 190  
**Can safely delete:** ~70 files (saving you significant space!)

---

## 🗑️ SAFE TO DELETE IMMEDIATELY

### 1. Old BWAC Website Versions (32 files)
**Delete all these — keep only the latest:**
```
angling-club-complete.html (and _1 through _10)
angling-club-design-1.html
angling-club-design-2.html
angling-club-design-3.html (and all variants)
angling-club-with-admin.html
big-waters-angling-club.html
big-waters-club-booking.html
bigwaters-updated.jsx (and _1, _2)
bwac-matches-2026_1.html through _10.html
wc-frame-connector-kit.html
```

**KEEP ONLY:**
- `index.html` (most recent, ready for Netlify)
- `bwac-matches-2026.html` (backup copy)

---

### 2. Old Venue Spreadsheets (7 files)
**Delete:**
```
venues.xlsx
venues_1.xlsx
venues_2.xlsx
venues_3.xlsx
venues_4.xlsx
venues_5.xlsx
venues_template.xlsx
```

**KEEP:** `venues_6.xlsx` (latest with correct coordinates)

---

### 3. Old Event Spreadsheets (5 files)
**Delete:**
```
events.xlsx
events_1.xlsx
events_2.xlsx
events_3.xlsx
events_4.xlsx
```

**KEEP:** `events_5.xlsx` (latest with all 32 events)

---

### 4. Old Bambu Studio Installers (3 files)
**Delete older versions:**
```
Bambu_Studio_mac-v02.03.00.70-20251014214058.dmg
Bambu_Studio_mac-v02.03.01.51.dmg
Bambu_Studio_mac-v02.04.00.70.dmg
```

**KEEP:** `Bambu_Studio_mac-v02.05.00.66.dmg` (latest version)

---

## 💾 CAN DELETE AFTER INSTALLATION (15 files)

These can be re-downloaded if needed:
```
Claude.dmg
Docker.dmg
Fusion Client Downloader.dmg
googlechrome.dmg
LocalAI.dmg
Microsoft_365_and_Office_16.101.25091314_BusinessPro_Installer.pkg
Microsoft_365_and_Office_16.101.25091314_BusinessPro_Installer.pkg.download
Microsoft_Office_LTSC_2024.pkg
node-v24.13.1.pkg
Ollama.dmg
TNAS PC-amd64-5.2.325.pkg
Visual Studio Code.app
Wondershare_Filmora_Installer.dmg
```

**If already installed → delete. If not → install first, then delete.**

---

## 🔍 REVIEW THESE (8 files)

Duplicate 3D print files with (2), (3), (4) — keep only the version you use:
```
AMS 2 Pro Funnel Savers - Dual Color - 28LH(2).3mf
AMS_disconnect_tool-plain(2).3mf
AMS2PRO_Robust_Desiccant_Box_2025-08-15(2).3mf
Deeplee 199mm flat(2).3mf
Deeplee 199mm flat(3).3mf
FireHD8StandBF3D(2).3mf
V2(4).3mf
w1_d0.5(2).3mf
```

---

## 📁 ORGANIZE WHAT'S LEFT

After deleting, create these folders and move files:

### `/Downloads/3D Printing/`
Move all `.3mf` and `.stl` files here (93 files)

### `/Downloads/Documents/`
Move PDFs and docs:
- `2024_September_Statement.pdf`
- `MyVodafoneBill_2025-12-15.pdf`
- `SEV__2023-08-29_.doc`
- `COMPLETE_GUIDE.md`

### `/Downloads/Spreadsheets/`
Move CSV/XLSX files:
- `venues_6.xlsx`
- `events_5.xlsx`
- Bank CSVs (00379137_*.csv)
- `data.csv`, `depth_map_data.csv`

### `/Downloads/Web Projects/`
Move remaining web files:
- `index.html`
- `bwac-matches-2026.html`
- `bwac_matches_2026.ics`
- Config files (`.yaml`, `.cfg`)

### `/Downloads/Images/`
Move image files (`.jpg`, `.png`, `.avif`, `.svg`)

---

## ⚡ QUICK DELETE COMMAND (Mac Terminal)

**WARNING:** This deletes files permanently. Review the list first!

```bash
cd ~/Downloads

# Delete old BWAC website versions
rm -f angling-club-*.html big-waters-*.html bigwaters-*.jsx bwac-matches-2026_*.html wc-frame-connector-kit.html

# Delete old spreadsheet versions
rm -f venues.xlsx venues_[1-5].xlsx venues_template.xlsx events.xlsx events_[1-4].xlsx

# Delete old Bambu Studio installers
rm -f Bambu_Studio_mac-v02.03.* Bambu_Studio_mac-v02.04.*

# Delete software installers (if already installed)
# rm -f *.dmg *.pkg Visual\ Studio\ Code.app
```

---

## 📊 SPACE SAVINGS

**Estimated cleanup:**
- 47 duplicate/old versions
- 15 software installers (if installed)
- **Total:** ~62-70 files removed
- **Folders organized:** From 1 messy folder → 5 clean folders

---

**After cleanup you'll have:**
- ✅ Latest BWAC website ready to upload
- ✅ Latest venue/event spreadsheets
- ✅ All 3D print files organized
- ✅ Documents sorted
- ✅ ~70 fewer files cluttering your Downloads
