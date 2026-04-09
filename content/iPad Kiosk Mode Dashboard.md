---
tags: [project, home-assistant, iPad, kiosk, dashboard]
status: paused
priority: medium
created: 2026-04-06
updated: 2026-04-07
---

# iPad Kiosk Mode Dashboard

**Status:** 🟡 Paused — next step is creating the kiosk HA user
**Related:** [[Claude Cowork Dashboard]] | [[Home Assistant Config Review]]
**IoT config files:** `~/Downloads/IoT_Config/`

---

## INSTRUCTIONS — How to Complete This Project

> *To resume: open a new Cowork session and say: "Please help me finish setting up my iPad as a Home Assistant kiosk — see the iPad Kiosk Mode Dashboard note in my Obsidian vault for where I left off."*

### What This Project Is

Setting up an iPad as a permanent, wall-mounted Home Assistant kiosk display. The `?kiosk` URL parameter (from the HA Kiosk Mode integration) hides the HA sidebar and top bar, giving a clean full-screen dashboard view.

### Current Progress

- ✅ HTTPS connection to HA established on iPad
- ✅ Home Screen shortcut created
- ⬜ Kiosk user created in HA
- ⬜ Default dashboard set for kiosk user
- ⬜ Final Home Screen shortcut updated with `?kiosk` and kiosk user session

---

## Step-by-Step: Complete Setup

### Step 1 — Create a Dedicated Kiosk User in HA

A dedicated non-admin user solves two problems at once: it fixes the post-login redirect to the wrong dashboard AND prevents sidebar access to settings.

1. In HA: **Settings → People → Add Person**
2. Create user — e.g. name: "Kiosk"
3. Set a simple password (this iPad will always be logged in as this user)
4. **Critical:** Ensure **Administrator is turned OFF**

### Step 2 — Set the Default Dashboard for the Kiosk User

1. On the iPad, log into HA using the new Kiosk user credentials
2. Navigate to the dashboard you want displayed
3. Tap the **profile icon** (bottom left of HA)
4. Find **Default Dashboard** and select your chosen dashboard
5. This setting is saved per-user — the kiosk user will always land here after login

### Step 3 — Create the Kiosk Home Screen Shortcut

1. In Safari on the iPad, navigate to your HA dashboard
2. Add `?kiosk` to the URL:
   ```
   https://192.168.x.x:8123/lovelace/dashboard-name?kiosk
   ```
3. **Share → Add to Home Screen**
4. Give it a name and icon

### Step 4 — Lock Down the iPad (Optional but Recommended)

Use **Guided Access** (Settings → Accessibility → Guided Access) to prevent switching apps:
1. Enable Guided Access with a passcode
2. Open the HA Home Screen shortcut
3. Triple-click the side button to start Guided Access
4. iPad is now locked to the HA dashboard

---

## ESPHome / IoT Config Files

Config files are in `~/Downloads/IoT_Config/`:
- `ld2450_esphome_example.yaml` — ESPHome config example for LD2450 presence sensor
- `test.yaml` — test config
- `user_wifi.cfg` — WiFi configuration

---

## Network Details

HA is accessible on the local network via HTTPS. Check your router or HA network settings for the current IP address.

---

## Next Steps

- [ ] Create "Kiosk" user in HA (Settings → People → Add Person, non-admin)
- [ ] Log into HA on iPad as Kiosk user
- [ ] Set Default Dashboard via profile icon
- [ ] Navigate to dashboard, add `?kiosk` to URL, Add to Home Screen
- [ ] Optionally enable Guided Access to lock iPad to HA
