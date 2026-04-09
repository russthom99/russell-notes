---
tags: [project, NAS, terramaster, files, python, scripts, music, photos]
status: paused
priority: medium
created: 2026-04-06
updated: 2026-04-07
---

# Network Share & File Organisation Scripts

**Status:** 🟡 Paused — scripts ready, NAS not yet run
**Related:** [[Claude Cowork Dashboard]] | [[Organise Downloads and Connect NAS]]
**TerraMaster NAS:** http://192.168.5.109 | Music share: `smb://192.168.5.179/Music` | Photo share: `smb://192.168.5.179/Photo`

---

## INSTRUCTIONS — How to Run the Scripts

> *To resume: mount the relevant NAS share in Finder, then open a Cowork session and say: "Please help me run the music organiser and photo duplicate finder scripts — the details are in the Network Share note in my Obsidian vault."*

### Prerequisites

**Python packages needed:**
```bash
pip3 install mutagen musicbrainzngs Pillow requests --break-system-packages
```

**Mount the NAS in Finder first:**
1. Open Finder → press **⌘K**
2. Type `smb://192.168.5.179/Music` (or `/Photo`) → Connect
3. Enter TerraMaster credentials
4. Share appears under Locations in Finder sidebar

---

## Script 1: Music Organiser

**File:** `~/Downloads/music_organizer.py`

**What it does:**
- Organises music files into `Artist/Album/Track Number - Track Title` folder structure
- Looks up track metadata via MusicBrainz API
- Adds album artwork where missing
- Removes duplicate tracks (keeps the highest quality/bitrate version)
- Reports any tracks it cannot find metadata for

**How to run:**
```bash
# ALWAYS do a dry run first — preview changes without moving anything
python3 ~/Downloads/music_organizer.py --dry-run

# Review the dry run output carefully, then run for real:
python3 ~/Downloads/music_organizer.py
```

**⚠️ Important:** Do the dry run first and review the output before letting it make changes. The script moves/deletes files — this cannot easily be undone.

**Target path:** `/Volumes/Music` (the mounted NAS share)

---

## Script 2: Photo Duplicate Finder

**File:** `~/Downloads/find_duplicate_photos.py`

**What it does:**
- Scans `/Volumes/Photo` for duplicate image files using SHA-256 content hashing
- Groups duplicates together and produces a report
- Does NOT delete anything — report only, you decide what to remove

**How to run:**
```bash
python3 ~/Downloads/find_duplicate_photos.py
```

**Target path:** `/Volumes/Photo` (mount `smb://192.168.5.179/Photo` first)

**Output:** A report listing all duplicate groups with file paths and sizes. Review the report, then manually delete the copies you don't want to keep.

---

## NAS Connection Details

| Share | SMB Path | Purpose |
|-------|----------|---------|
| Music | `smb://192.168.5.179/Music` | Music library |
| Photos | `smb://192.168.5.179/Photo` | Photo archive |
| General | `smb://192.168.5.109` | Full NAS access |
| Web UI | http://192.168.5.109 | TerraMaster TOS interface |

---

## Next Steps

- [ ] Mount `smb://192.168.5.179/Music` in Finder
- [ ] Run music organiser **dry run** and review output before proceeding
- [ ] Run music organiser for real (after confirming dry run looks correct)
- [ ] Mount `smb://192.168.5.179/Photo` in Finder
- [ ] Run photo duplicate finder and review report
- [ ] Manually delete duplicate photos based on report
