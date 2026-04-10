---
tags: [project, obsidian, publishing, github-pages]
status: active
created: 2026-04-09
---

# Quartz Publish — Obsidian to GitHub Pages

**Status:** ✅ Live  
**Live site:** https://russthom99.github.io/russell-notes  
**GitHub repo:** https://github.com/russthom99/russell-notes  

**Instructions file:** [[Instructions/Quartz Publish INSTRUCTIONS]]

---

## What It Does

Publishes the entire Obsidian vault (`~/Claude_projects/Obsidian/`) as a public website using [Quartz](https://quartz.jzhao.xyz/), hosted for free on GitHub Pages. Includes:

- Interactive graph view
- Full-text search
- Backlinks on every note
- Wiki-link support
- Auto-rebuild on every sync

---

## Setup Summary

- **Local Quartz folder:** `~/quartz`
- **Vault linked via symlink:** `~/quartz/content` → `~/Claude_projects/Obsidian/`
- **Deploy trigger:** push to `main` branch via GitHub Actions
- **Homepage:** `index.md` in vault root

---

## How to Publish Updates

After editing notes in Obsidian, run in Terminal:

```bash
cd ~/quartz && npx quartz sync
```

Site rebuilds automatically within 1–2 minutes.

---

## Related

**Related:** [[Claude Cowork Dashboard]]
