# Study Shelf

A single installable hub that links out to your two apps:

- **The Journey** — study planner (https://agent-6a5b98ffeadc63883b09d--mellow-fudge-d37897.netlify.app/)
- **Marginalia** — reading companion (https://agent-6a5bad5b0de448--inquisitive-meerkat-d3a883.netlify.app/)

## Files

```
index.html        → the hub page (matches storied-dodol-240cb8.netlify.app design)
manifest.json      → name "Study Shelf", olive theme (#19221d), icons
service-worker.js  → caches the hub shell for offline/instant loading
icons/             → generated book-stack icon set
```

## Deploy

1. Create a new GitHub repo and upload all files in this folder to its root
   (not inside a subfolder — `index.html` must sit at the repo root, or be
   served from the root via GitHub Pages).
2. Repo → **Settings → Pages** → Deploy from branch → `main` / root.
3. Wait for the Pages URL (e.g. `https://yourname.github.io/study-shelf/`)
   to go live.
4. Go to **pwabuilder.com**, paste that URL, and let it scan the manifest
   and service worker.
5. Use PWABuilder's package options to generate Android / iOS / Windows
   installers, or just confirm "Add to Home Screen" works from the URL
   directly on your phone.
