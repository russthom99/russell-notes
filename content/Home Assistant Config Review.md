---
tags: [project, home-assistant, automation, config, security]
status: complete
priority: done
created: 2026-04-06
updated: 2026-04-07
---

# Home Assistant Config Review

**Status:** ✅ Complete
**Related:** [[Claude Cowork Dashboard]] | [[iPad Kiosk Mode Dashboard]]
**Config file location:** `~/Desktop/configuration.yaml`

---

## INSTRUCTIONS — How to Apply the Fixes

> *To resume: open the HA config folder in Cowork and say: "Please read the Home Assistant Config Review note in my Obsidian vault and help me apply the remaining fixes."*

### Output Files Created (in session)

| File | Purpose |
|------|---------|
| `ha-config-analysis.md` | Full findings report — 12 issues across critical/bug/warning/tidy categories |
| `configuration-tidied.yaml` | Cleaned config with all fixes applied — **use this as your new configuration.yaml** |
| `secrets-template.yaml` | Template for `secrets.yaml` — fill in your actual credentials |

### How to Apply

1. **Create `secrets.yaml`** using `secrets-template.yaml` — fill in your real API key and iCloud password
2. **Replace `configuration.yaml`** with `configuration-tidied.yaml`
3. **Restart Home Assistant** to apply changes
4. **Verify** that previously broken sensors now appear (Ceiling Light link quality, `time_date`, `average` platforms)

---

## All Issues Found and Fixed

### 🚨 Critical — Fix These First

**1. VoiceRSS API key exposed in plain text**
- Was: hardcoded in `configuration.yaml`
- Fixed: moved to `secrets.yaml` via `!secret voicerss_api_key`

**2. iCloud CalDAV password exposed in plain text**
- Was: hardcoded in `configuration.yaml`
- Fixed: moved to `secrets.yaml` via `!secret icloud_caldav_password`
- ⚠️ **The original password must be considered compromised.** Go to https://appleid.apple.com → revoke the app-specific password → generate a new one → add the new one to `secrets.yaml`

### 🐛 Silent Bugs (Breaking Things Right Now)

**3. Duplicate `mqtt: sensor:` blocks**
- YAML silently drops the first duplicate key, so the Ceiling Light link quality sensor was never loading
- Fixed: two `mqtt: sensor:` blocks merged into one

**4. Wrong platform section for `time_date` and `average`**
- Both were listed under `binary_sensor:` — they are sensor platforms, not binary sensor platforms
- YAML loads without error but the sensors fail silently
- Fixed: both moved to `sensor:` section

### ⚠️ Operational Issues

**5. Debug logging left on**
- `zigpy`, `bellows`, `zha`, `pyscript` were all at DEBUG level
- Fixed: reduced to `info` (debug blocks kept as comments for easy re-enabling)

**6. `emulated_hue` deprecated in recent HA**
- The native Alexa integration is already in the file (commented out) — it's a better replacement
- Flagged but not auto-removed; uncomment the native Alexa config when ready

**7. Octopus REST sensor using outdated URL**
- Was targeting `AGILE-18-02-21` tariff URL from 2018 — likely dead
- Recommendation: use HACS Octopus Energy integration instead (far more robust)

**8. iPhone XR still in notify group**
- `Family_Phones` notify group contained iPhone XR alongside the iPhone 15 Pro
- Fixed: iPhone XR removed

### 🧹 Tidy

- Empty `exposed_domains:` block removed
- Redundant comments cleaned up
- Excess blank lines removed

---

## ⚠️ Urgent Action Still Required

- [ ] **Revoke** the exposed iCloud app-specific password at https://appleid.apple.com
- [ ] **Generate a new** app-specific password and add it to `secrets.yaml`
- [ ] **Apply** `configuration-tidied.yaml` as your new `configuration.yaml`
- [ ] **Consider** switching Octopus REST sensor to HACS Octopus Energy integration
