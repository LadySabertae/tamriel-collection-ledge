TAMRIEL COLLECTION LEDGER · CONSOLIDATED DEVELOPMENT BUILD v8

This installable Progressive Web App is designed for GitHub Pages and Android Chrome.

CONTENTS
- index.html: application, collection dataset, item details, roster manager
- manifest.webmanifest: install metadata
- service-worker.js: offline app-shell cache (v8)
- icons/: app icons
- .nojekyll: disables Jekyll processing

PUBLISHING
Upload the contents of this folder to the root of the existing GitHub Pages repository. Do not upload until the owner approves the consolidated build. Preserve the existing repository URL and Pages settings.

CURRENT DATASET
The starter ledger contains 10 multi-piece collections and 179 listed entries. It is not a complete database of every ESO collectible. Item-level details include locations, acquisition instructions, source references, and verification notes where available. Some map-based entries intentionally direct users to a linked map when the source does not provide a precise written landmark.

PROGRESS AND BACKUPS
Progress is stored locally per roster and character in this browser. Removed rosters and characters are archived rather than erased; the roster manager can restore them. Export progress includes active and archived progress. Export a backup before clearing browser data or changing devices.

PWA INSTALLATION
Serve over HTTPS. On Android, open the published GitHub Pages address in Chrome and choose Install app or Add to Home screen. Offline availability begins after the app shell has been cached once.


Version 9 mobile layout update: the roster selector, character selector, management button, search field, export button, and reset button use a responsive two-column Android toolbar layout. Selector labels are kept visible with ellipsis when long; action buttons wrap their labels instead of clipping.
