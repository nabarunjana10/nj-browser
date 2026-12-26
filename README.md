# NJ Browser

A free iPhone-friendly Progressive Web App for browsing websites and opening local HTML files.

## Features
- Open .html and .htm files using the iPhone Files picker, including iCloud Drive and On My iPhone.
- Save imported HTML files in a local IndexedDB library for reopening.
- Address bar, search, back/forward, refresh, tabs, bookmarks and Safari handoff.
- Dark interface and offline app-shell caching.

## Publish with GitHub Pages
1. Open this repository's Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select main and / (root), then Save.
4. Wait for Pages to publish and open the URL in Safari.
5. Tap Share → Add to Home Screen.

## iPhone limitations
This is a PWA, not a native browser. It cannot replace Safari or provide a separate browser engine. Some websites block embedded display; use Safari handoff for those sites. HTML with embedded CSS and JavaScript works best. Neighboring assets may not be available automatically.

Imported HTML is stored in the browser's local IndexedDB and is not uploaded to a server. Only open HTML files from sources you trust; local pages can contain scripts.