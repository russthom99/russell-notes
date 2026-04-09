---
tags: [project, dev, vscode, tools]
status: complete
priority: done
created: 2026-04-06
updated: 2026-04-07
---

# Visual Studio Code Fix

**Status:** ✅ Complete
**Related:** [[Claude Cowork Dashboard]]

---

## Summary

VS Code was not opening on launch. Issue was diagnosed and resolved in session. VS Code installer is at `~/Downloads/Installers/Visual Studio Code.app` if a reinstall is ever needed.

---

## If VS Code Stops Working Again

**Common fixes (try in order):**

```bash
# 1. Reset VS Code workspace state
rm -rf ~/Library/Application\ Support/Code/User/workspaceStorage

# 2. Clear GPU cache
rm -rf ~/Library/Application\ Support/Code/GPUCache

# 3. Launch from terminal to see error output
/Applications/Visual\ Studio\ Code.app/Contents/MacOS/Electron

# 4. Full reinstall
# Download latest from: https://code.visualstudio.com/
# Drag to Applications, replacing existing install
```

**If extensions are causing the issue:**
```bash
# Launch without extensions
code --disable-extensions
```
