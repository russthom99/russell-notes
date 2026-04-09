# NAS for Docker & Plex — Research Notes

**Date:** 2026-04-07
**Tags:** #nas #docker #plex #homelab #hardware

---

## Context

Looking for a 2-bay NAS to run Docker and Plex, with 1–2 simultaneous streams.

---

## Key Considerations for NAS + Docker

- Prefer **x86/Intel CPU** over ARM — broader Docker image compatibility
- **AVX CPU support** required for certain containers (MongoDB 5/6, Home Assistant Supervisor, ERPNext, Minecraft, etc.)
- Minimum **4GB RAM**, expandable preferred — more headroom for Docker alongside Plex
- **Hardware transcoding** (Intel QuickSync) is essential for 4K — requires Plex Pass to unlock

---

## Recommended Options (General)

### Synology
- **DS725+** — 2-bay, Intel N300, best-in-class DSM software, most polished experience
- **DS925+** — 4-bay equivalent
- Best for: plug-and-play, large community, software polish

### TerraMaster
- **F2-425** — 2-bay, Intel N5095, 4GB DDR4 (expandable to 16GB), 2.5GbE, ~£150–180 diskless
- **F4-424 Pro** — 4-bay, Intel Core i3, 32GB DDR5, dual 2.5GbE, stronger for heavy workloads
- Best for: value, solid hardware specs, Docker-capable

### UGREEN NASync DXP2800 / DXP4800 Plus
- Intel N100, good Docker headroom, premium build quality
- Growing alternative to Synology/QNAP

### Unraid / TrueNAS Scale (DIY route)
- Run on own x86 hardware (mini PC, etc.)
- Maximum flexibility, best Docker experience
- Unraid: best for mixed drive sizes, Plex, VMs
- TrueNAS Scale: enterprise-grade, steeper learning curve

---

## Final Recommendation — 2-Bay Plex + Docker

### ✅ TerraMaster F2-425

| Spec | Detail |
|---|---|
| CPU | Intel Celeron N5095, quad-core, up to 2.9GHz |
| RAM | 4GB DDR4 (expandable to 16GB) |
| Network | 2.5GbE |
| Transcoding | Intel integrated graphics (hardware via Plex Pass) |
| Noise | ~19dB — near silent |
| Price | ~£150–180 (diskless) |

**Why:** Comfortably handles 1–2 Plex streams with headroom to spare. Good value vs Synology DS725+. Hardware transcoding capable with Plex Pass.

**Trade-off:** TOS software less polished than Synology DSM. Smaller community.

---

## Setup Checklist

- [ ] **Plex Pass** — required for hardware transcoding (lifetime or monthly)
- [ ] **NAS-rated drives** — WD Red Plus or Seagate IronWolf recommended
- [ ] **Upgrade RAM to 8GB** — cheap, gives Docker containers more breathing room
- [ ] **Run Plex via Docker container** (not native TOS app) — more stable, easier to update
  - Use `linuxserver/plex` image
  - Map media volume paths via Docker volume settings
  - Enable hardware transcoding passthrough in container config

---

## Notes on TerraMaster + Plex in Docker

- Native TOS Plex app has had stability issues on some models (frequent "configuring" state)
- Running via Docker is well-documented and reported as more stable
- TOS 6 now supports Plex and Jellyfin natively via App Centre, but Docker route preferred
- HDMI output is inactive on TerraMaster units — streaming is network-only

---

## Sources

- [MariusHosting — Best Synology NAS for Docker](https://mariushosting.com/synology-best-nas-for-docker/)
- [NAS Compares — TerraMaster TOS 6 Review](https://nascompares.com/review/terramaster-tos-6-software-review-2025-2026/)
- [Rosenberry Rooms — Best NAS for Plex 2026](https://www.rosenberryrooms.com/best-nas-drives-for-plex-media-server/)
- [TerraMaster Forum — Plex in Docker guide](https://forum.terra-master.com/en/viewtopic.php?t=2715)
