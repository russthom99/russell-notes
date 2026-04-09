---
tags: [project, NAS, linux, zyxel, selfhosted, debian]
status: paused
priority: low
created: 2026-04-06
updated: 2026-04-07
---

# Zyxel NSA310 — Alternative OS

**Status:** 🟡 Paused
**Related:** [[Claude Cowork Dashboard]]

---

## INSTRUCTIONS — How to Resume This Project

> *To resume: open a new Cowork session and say: "I want to continue the Zyxel NSA310 OS install project — please read the Zyxel NSA310 note in my Obsidian vault for full context."*

### What This Project Is

Installing Debian Linux (or OpenMediaVault on top) on a Zyxel NSA310 NAS to replace the stock Zyxel firmware with a modern, maintained OS for file sharing, media serving, and self-hosting.

---

## Hardware

| Component | Detail |
|-----------|--------|
| CPU | Marvell Kirkwood ARM (`armel` architecture) |
| RAM | 128MB |
| Stock firmware | Zyxel NAS OS (end of life) |

**Constraints from the hardware:**
- 128MB RAM rules out TrueNAS entirely
- OpenMediaVault will be tight on RAM — it has been done but requires older OMV versions
- Only `armel` architecture builds are compatible

---

## Recommended Approach: Debian Linux

The most reliable path. The [Doozan forum](https://forum.doozan.com) community maintains custom Kirkwood kernels up to 6.13/6.15 (as of early 2025), which is impressive for hardware this old. You get a fully functional Linux server for Samba/NFS file sharing, media serving, etc. No pretty web UI out of the box, but solid and well-supported.

**Optional:** Install OpenMediaVault on top of Debian for a web UI — but note that newer OMV versions have reported issues with `armel`, so you'd likely be on an older OMV version without security updates.

---

## Install Process (High Level)

The install is done via a USB drive — the stock U-Boot bootloader doesn't support ethernet boot.

1. **Back up all data on the NSA310 first** — there is a small risk of bricking if something goes wrong during the U-Boot flash
2. Download the correct Debian rootfs image for NSA310/Kirkwood from the Doozan forum
3. Prepare a USB drive with the rootfs image
4. Flash U-Boot (the bootloader) — follow the Doozan guide exactly
5. Boot from USB and complete the Debian install
6. Configure Samba/NFS for file sharing

---

## Key Resources

| Resource | URL |
|----------|-----|
| **Doozan Forum** (primary resource) | https://forum.doozan.com |
| Doozan Kirkwood kernels thread | https://forum.doozan.com/read.php?2,12096 |
| Debian on NSA310 guide (Davide Gironi) | https://davidegironi.blogspot.com/2018/12/debian-and-openmediavault-on-zyxtel.html |
| OMV on NSA310 forum thread | https://forum.openmediavault.org/index.php?thread/25157 |

---

## Next Steps

- [ ] **Back up all current data on the NSA310** before touching anything
- [ ] Visit the Doozan forum and find the current recommended Kirkwood rootfs image for NSA310
- [ ] Read through the install guide carefully before starting
- [ ] Prepare a USB drive with the image
- [ ] Follow the U-Boot flash procedure — do not rush this step
