CODING JOURNEY TRACKER — INSTALLABLE WEB APP

This folder is a ready-to-host Progressive Web App (PWA). It can be installed on Android and desktop browsers after it is hosted on an HTTPS website. It also caches the app shell for offline opening after the first visit.

ANDROID INSTALL
1. Publish the contents of this folder to an HTTPS static host (for example, a GitHub Pages site). Keep index.html, manifest.webmanifest, sw.js, and the icons folder together.
2. Open the published website in Chrome on your Android phone.
3. Tap the browser menu (⋮) and choose “Install app” or “Add to Home screen”.
4. Confirm. Coding Journey will appear in your app drawer/home screen and open in its own app window.

DATA
- Entries are stored locally in the browser/app on that device.
- Before switching from the old local HTML file, export a JSON backup there, then use Import backup in the installed app.
- Continue exporting backups periodically.

NOT AN APK
This is an installable PWA, not a native Android APK. It does not need the Play Store. Hosting over HTTPS is required for proper PWA installation and offline support.
