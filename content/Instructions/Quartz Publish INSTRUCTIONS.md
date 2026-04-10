# Quartz Publish — Setup & Recreation Guide

## What This Is

Quartz is a free, open-source tool that publishes your Obsidian vault as a public website with an interactive graph view, backlinks, and full-text search. It's hosted on GitHub Pages (free).

**Live site:** https://russthom99.github.io/russell-notes  
**GitHub repo:** https://github.com/russthom99/russell-notes  
**Local Quartz folder:** ~/quartz  
**Obsidian vault:** ~/Claude_projects/Obsidian/ (symlinked into ~/quartz/content)

---

## Prerequisites

- Node.js v18+ — check with `node --version`
- Git — check with `git --version`
- GitHub account (russthom99)
- GitHub Personal Access Token with **repo** and **workflow** scopes

---

## Full Recreation Steps

### 1. Clone and install Quartz

```bash
cd ~
git clone https://github.com/jackyzha0/quartz.git
cd quartz
sudo chown -R 501:20 "/Users/russell/.npm"
npm i
```

### 2. Initialise

```bash
npx quartz create
```

Choose **Empty Quartz** when prompted. Accept all other defaults.

### 3. Link Obsidian vault

```bash
rm -rf ~/quartz/content
ln -s ~/Claude_projects/Obsidian ~/quartz/content
```

### 4. Create homepage

Create `~/Claude_projects/Obsidian/index.md`:

```markdown
---
title: Russell's Notes
---

# Welcome

This is Russell's personal knowledge base — projects, research, and reference notes.

## Start here

- [[Claude Cowork Dashboard]] — overview of all active projects
```

### 5. Preview locally

```bash
cd ~/quartz
npx quartz build --serve
```

Open http://localhost:8080 to verify it works.

### 6. Create deploy workflow

```bash
mkdir -p ~/quartz/.github/workflows
cat > ~/quartz/.github/workflows/deploy.yml << 'EOF'
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - main

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Install Dependencies
        run: npm ci
      - name: Build Quartz
        run: npx quartz build
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-22.04
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
EOF
```

### 7. Create GitHub repo and push

1. Create a new empty public repo at github.com/new (no README)
2. Run:

```bash
cd ~/quartz
git remote set-url origin https://github.com/russthom99/russell-notes.git
git branch -M main
npx quartz sync --no-pull
```

Use Personal Access Token (repo + workflow scopes) as password.

### 8. Enable GitHub Pages

Go to repo → Settings → Pages → Source → **GitHub Actions**

---

## Day-to-Day Publishing

After editing notes in Obsidian, publish updates with:

```bash
cd ~/quartz && npx quartz sync
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `EACCES` npm error | Run `sudo chown -R 501:20 "/Users/russell/.npm"` |
| 404 on localhost | Create `index.md` in vault root |
| Push rejected (workflow scope) | Regenerate GitHub token with `workflow` scope ticked |
| Deploy workflow not appearing | Manually create `.github/workflows/deploy.yml` (see Step 6) |
| Site not updating | Check Actions tab on GitHub for build errors |
