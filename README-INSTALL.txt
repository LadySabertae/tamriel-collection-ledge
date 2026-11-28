TAMRIEL COLLECTION LEDGER · EXPANDED FOUNDATION

This package is a Progressive Web App intended for GitHub Pages hosting.

CONTENTS
- index.html: application interface and current starter collection data
- manifest.webmanifest: Android install metadata
- service-worker.js: offline app-shell cache
- icons/: app icons derived from the supplied background artwork

PUBLISHING
Upload the CONTENTS of this folder to the root of your public GitHub repository, then enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).

IMPORTANT
The 10 current collections are the existing starter dataset, not a complete ESO database. The item detail dialog is implemented with three screens. Item-specific location and acquisition facts are explicitly marked pending until verified; the app does not invent those facts. Progress is saved in browser storage per roster and character. Export progress before clearing browser data or changing browsers.

PWA INSTALLATION
The app must be served over HTTPS (GitHub Pages provides HTTPS). On Android, open the published HTTPS address in Chrome and choose Install app or Add to Home screen.
