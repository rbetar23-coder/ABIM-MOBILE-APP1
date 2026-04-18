# ABIM Board Prep PWA Starter

Files included:
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- ABIM_master_v11.json
- ABIM_master_v11.csv

## Fastest upload path (GitHub Pages)
1. Create a new GitHub repository.
2. Upload all files from this folder to the repository root.
3. In GitHub: Settings → Pages → Deploy from branch → main / root.
4. Wait for the Pages URL.
5. Open that URL in iPhone Safari.
6. Tap Share → Add to Home Screen.

## What this does
- Makes your HTML installable on iPhone as a PWA.
- Adds offline caching for the app shell.
- Keeps your existing interface with minimal rewrite.

## Notes
- Your current HTML already embeds app data directly, so it should work immediately.
- The JSON/CSV files are included as backups/import sources.
- If you later want true App Store distribution, wrap this PWA with Capacitor.
