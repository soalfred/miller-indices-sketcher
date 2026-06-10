# Miller Indices Sketcher

Type Miller indices the way a question gives them and see the correct 3D sketch — for checking crystallography practice answers (MA2700 style).

- `( )` = plane, `[ ]` = direction, `-` before a digit = bar (negative index)
- 3 indices → cubic cell, 4 indices → hexagonal (Miller–Bravais) cell
- Examples: `(124)`, `[1-10]`, `(3-12)`, `(0001)`, `(10-10)`, `[11-20]`
- Shows intercepts, the shifted origin O′ for negative indices, and validates
  i = −(h+k) and t = −(u+v) for hexagonal indices
- Drag to rotate, scroll to zoom, double-click to reset the view

## Run locally

No build step, no dependencies to install — it's a single `index.html`
(three.js is loaded from a CDN, so you need internet access).

**Option 1 — just open it:** double-click `index.html`.

**Option 2 — VS Code:** install the **Live Server** extension, open this
folder, right-click `index.html` → *Open with Live Server*. The page
reloads automatically whenever you edit the file.

## Deploy free on GitHub Pages

1. Create a new repository on GitHub (e.g. `miller-indices-sketcher`).
2. Push this folder to it (see commands below).
3. On GitHub: **Settings → Pages → Source: Deploy from a branch**,
   choose `main` and `/ (root)`, save.
4. After ~1 minute your app is live at
   `https://<your-username>.github.io/miller-indices-sketcher/`.

```bash
git init
git add .
git commit -m "Miller indices sketcher"
git branch -M main
git remote add origin https://github.com/<your-username>/miller-indices-sketcher.git
git push -u origin main
```
