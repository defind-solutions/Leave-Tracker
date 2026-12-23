2027 Leave Dashboard – installable web app

1. Upload the CONTENTS of this folder to a GitHub repository (or any HTTPS static host).
2. Enable GitHub Pages for the repository (Settings > Pages > Deploy from branch; select main and /root).
3. Open the published HTTPS page in Chrome or Edge.
4. Use the Install button in the dashboard header, or browser menu > Install 2027 Leave Dashboard.
5. Once installed, it opens in its own app window without browser tabs/address bar.
6. The service worker caches the app shell for offline use. Leave edits are saved locally in that browser profile.

Important:
- A PWA cannot be installed from file:// or a plain local HTML file. It must be served from HTTPS (localhost is allowed for development).
- The leave dashboard stores data in browser localStorage; it does not sync between devices.
