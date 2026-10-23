# Orb Collection

A gallery of 3D orbs. Select an orb to see its HTML code (left) and a live 3D preview (right).
The viewer has two switches: **Editor** (Dracula dark / light code theme) and **Orb mode** (dark / light).

## Transparent background
Every orb renders on a transparent canvas (no background colour, no stars), so it sits on top of whatever page colour you use. Keep it that way in new orbs: `new THREE.WebGLRenderer({ alpha: true })`, `renderer.setClearColor(0x000000, 0)`, no `scene.background`, `background: transparent` on `html, body`, and no `<meta name="color-scheme">` (it makes an iframe opaque). When you embed an orb, if your page sets `color-scheme: dark`, put `color-scheme: light` on the `<iframe>` so the browser does not paint a white box behind it.

## Add a new orb
1. Put your orb file in `orbs/` (one self-contained `.html` file).
2. Add a line to `orbs/manifest.json`: `{ "name": "My Orb", "file": "my-orb.html" }`
   (add `"featured": true` to show it large at the top of the page).
3. Commit and push.

## Make an orb work in light and dark
Copy the theme lines from any orb in `orbs/`. An orb picks its mode from, in order:
`?theme=dark|light` in its URL, then the visitor's system setting. It also listens for
`window.postMessage({ orbTheme: 'dark' | 'light' }, '*')` so the host page can switch it live.
On a dark page use glowing colors (additive blending); on a white page use deeper colors with normal blending.

## Publish on GitHub Pages
Repo → Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.

## Test locally
Do not double-click `index.html` (browsers block loading the code). Run:
`python -m http.server 8000` and open http://localhost:8000
