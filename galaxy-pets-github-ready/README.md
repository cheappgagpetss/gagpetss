# Galaxy Pets — GitHub Pages Site

A modern, galaxy-themed static site for selling pets and levels. One file: `index.html` (works with GitHub Pages — no build tools).

## Quick Start (GitHub Web UI)
1. Create a new public repository, e.g. `galaxy-pets`.
2. Upload these files to the repo **root**:
   - `index.html`
   - `.nojekyll`
   - `README.md`
   - `LICENSE` (optional but recommended)
   - `favicon.svg` (optional)
3. Go to **Settings → Pages**:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` and **/(root)**
   - **Save**
4. After ~1 minute, your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

## Customize
- In `index.html`, replace:
  - `your.email@example.com`
  - `yourDiscordName#1234`
- Edit pet list/prices inside the `petsPage()` function.

## Notes
- `.nojekyll` prevents Jekyll processing so Pages serves the static files as-is.
- All UI is client-side; no server or database required.

Generated on 2025-09-19.
