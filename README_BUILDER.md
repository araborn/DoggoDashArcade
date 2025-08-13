# Doggo Dash — Builder Package (Windows EXE + Offline PWA)

This repository/folder lets you produce a **ready-to-run Windows EXE** without installing anything fancy.
You have *two* ways to get the `.exe`:

---

## Option A — Build locally on Windows (fastest)

1) Install **Node.js LTS** from https://nodejs.org  
2) Open this folder in File Explorer and go to `app/`  
3) In the address bar type `cmd` (or Shift+Right-click → *Open in Terminal*) to open a terminal in `app/`  
4) Run:
```
npm install
npm run pack:win
```
5) Your EXE will be in `app/build/` (inside a folder named something like `DoggoDash_Arcade-win32-x64`).

Double-click the `.exe` to play. Press **F** for fullscreen. High scores are saved locally.

---

## Option B — Build via GitHub Actions (no local setup)

1) Create a new repo on GitHub (public or private)  
2) Upload **everything** from this folder to the repo (including `.github/workflows/windows-build.yml`)  
3) On GitHub: go to **Actions** tab → run **Build Windows EXE (DoggoDash)**  
4) Wait ~2–5 minutes, then go to the **Actions run → Artifacts** and download `DoggoDash_Arcade_Windows.zip`  
5) Unzip and run the included `.exe`

This uses GitHub's free Windows runner to build your Electron app.

---

## PWA (Offline Browser Version)

The `pwa/` folder contains the **offline-ready web version**. To use it locally:
```
cd pwa
python -m http.server 8080
```
Open http://localhost:8080 in Chrome/Edge. Use the browser's **Install** / **Add to desktop** to install.  
Works offline after first load.

---

## Controls
- **Arrows / WASD** — move
- **F** — toggle fullscreen (works in EXE; in browser it toggles document fullscreen)
- **Collect pellets**, avoid enemies, clear levels, enter initials for high scores

Enjoy!
