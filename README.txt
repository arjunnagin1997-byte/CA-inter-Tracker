CA Success Tracker – PWA package

FILES
- index.html: app dashboard
- manifest.webmanifest: install metadata
- sw.js: service worker for offline app-shell caching
- icon-192.png and icon-512.png: install icons

GITHUB PAGES DEPLOYMENT (Android / desktop browser)
1. Open your repository: ca-inter-tracker
2. In the repository root, upload ALL FIVE files from this package.
3. Replace existing files with the same names. Keep the exact filenames and lowercase extensions.
4. Commit the changes to the branch configured in Settings > Pages (usually main, /root).
5. Wait for GitHub Pages to publish.
6. Open the published site in Chrome while online once, then refresh.
7. Chrome menu (three dots) > Install app or Add to Home screen.

IMPORTANT
- The first visit must be online so the service worker can install and cache the app.
- The app shell can then open offline. Features needing internet are not included.
- Study data is saved in local browser storage on that device. It does not sync between devices.
- Download Backup periodically from the dashboard.
- The ₹49 Premium panel and ad area are previews/placeholders only. No payment or advertising is active.
- GitHub Pages is suitable for a demo/personal project, not as free hosting for a commercial SaaS business.
- If you update the app later, increment CACHE_NAME in sw.js (for example v2) so browsers fetch the new version.
