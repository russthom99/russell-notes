# River Tyne Dashboard — Deployment Guide

## Files
- `RiverTyneApp.jsx` — the entire app (3 charts + nav) in one file
- `App.js` — entry point that imports the app

## Option 1: Netlify Drop (quickest, ~5 mins)

```bash
# In your terminal:
npx create-react-app river-tyne
cd river-tyne
npm install recharts

# Copy files:
cp RiverTyneApp.jsx src/
cp App.js src/App.js

# Build:
npm run build
```
Then drag the `build/` folder to: https://app.netlify.com/drop
You'll get a live URL immediately. Free, no account needed.

## Option 2: CodeSandbox (no install)

1. Go to https://codesandbox.io → New Sandbox → React
2. In the left panel, add dependency: `recharts`
3. Create a new file `RiverTyneApp.jsx` and paste the contents
4. Replace `App.js` with the contents of `App.js` above
5. Share the sandbox URL

## Option 3: GitHub Pages

```bash
npx create-react-app river-tyne
cd river-tyne
npm install recharts gh-pages

# Add to package.json:
# "homepage": "https://YOURUSERNAME.github.io/river-tyne"
# "predeploy": "npm run build"
# "deploy": "gh-pages -d build"

cp RiverTyneApp.jsx src/
cp App.js src/App.js
npm run deploy
```
