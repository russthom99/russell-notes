---
tags: [project, web, netlify, github, deployment, BWAC]
status: complete
priority: done
created: 2026-04-06
updated: 2026-04-07
---

# Netlify Project Deployment

**Status:** ✅ Complete
**Related:** [[Claude Cowork Dashboard]] | [[BWAC Website]]

---

## INSTRUCTIONS — Ongoing Workflow

> *The site is live and auto-deploys on git push. No session resumption needed unless something breaks.*

### What Was Done

Retrieved project files from Netlify (the GitHub repo had only contained a README — actual project files had never been pushed to it). Files were pushed to GitHub and the site redeployed successfully via Netlify.

---

## How Auto-Deploy Works

Every time you push to the connected GitHub branch, Netlify automatically detects the push and redeploys — no manual steps needed.

```bash
# Standard update workflow:
git add .
git commit -m "Describe your changes"
git push
# → Netlify detects push and redeploys automatically
```

---

## If You Need to Redeploy Manually

1. Go to your Netlify dashboard
2. Find your site
3. Click **Deploys → Trigger deploy → Deploy site**

---

## If You Need to Re-Download Project Files from Netlify

If you ever lose local files and need to retrieve them from Netlify again:
1. Log into https://app.netlify.com
2. Go to your site → **Deploys**
3. Click on a successful deploy → **Download** (if available)
4. Or: clone from GitHub — the files should now all be there

---

## Deploying the River Tyne Dashboard (Separate Project)

The River Tyne React app (`~/Downloads/River_Tyne_Project/files/`) can be deployed separately:

```bash
# Option 1: Netlify Drop (quickest, ~5 mins)
npx create-react-app river-tyne
cd river-tyne
npm install recharts
cp RiverTyneApp.jsx src/
cp App.js src/App.js
npm run build
# Then drag the build/ folder to https://app.netlify.com/drop

# Option 2: GitHub Pages
npx create-react-app river-tyne
cd river-tyne
npm install recharts gh-pages
# Add to package.json: "homepage", "predeploy", "deploy" scripts
cp RiverTyneApp.jsx src/
cp App.js src/App.js
npm run deploy
```

Files: `~/Downloads/River_Tyne_Project/files/RiverTyneApp.jsx` and `App.js`
