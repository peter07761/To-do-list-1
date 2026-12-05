MY SIMPLE TO-DO PWA

Files:
- index.html: the app
- manifest.json: install/app details
- service-worker.js: offline support
- icon-180.png, icon-192.png, icon-512.png: starter app icon

IMPORTANT:
A PWA must be hosted on an HTTPS website to install and use its offline service worker.
It cannot be installed as a PWA just by opening the HTML file from the iPhone Files app.

Simple publishing option:
1. Upload these files to a static HTTPS host (for example, your own website or a static hosting service).
2. Open the published website in Safari on your iPhone.
3. Tap Share, then "Add to Home Screen".
4. Confirm the name and tap Add.

Your tasks are stored in this iPhone's browser storage. They are not synced to other devices.
If you clear Safari website data, your saved tasks may be deleted. Keep a separate backup for anything important.

ADDING YOUR OWN LOGO:
Replace icon-180.png, icon-192.png and icon-512.png with square PNG versions of your logo.
Keep the exact filenames. For best results, use a simple logo with a transparent or solid background and leave a little padding around it.
