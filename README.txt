GYM MANAGER PRO — Android-installable web app (PWA)

WHAT'S INCLUDED
- Owner PIN lock (set a 4-digit PIN on first launch)
- Add, edit and deactivate members
- Monthly, quarterly and yearly membership plan labels and fees
- Daily date-wise manual attendance
- Multiple/partial fee payment entries by member and fee month
- Outstanding balance calculations
- Monthly fee and attendance CSV exports for Excel
- Full JSON backup and restore
- Offline cache after the first successful load

IMPORTANT INSTALLATION NOTE
This package is a Progressive Web App (PWA), not a signed native Android APK.
To install it on Android, first publish the contents of this folder to an HTTPS static host (for example, a private hosting account or your own website). Open that HTTPS address in Chrome on Android, then use Chrome menu > Install app (or Add to Home screen). The service worker enables offline loading after the first visit.

DATA & PRIVACY
All records are stored locally in the browser on the device using localStorage. No cloud sync or server-side account is included. Export a JSON backup regularly. Clearing browser/site data can erase records. The PIN is a basic owner access screen, not strong encryption; do not store highly sensitive personal information.

DEPLOY
Upload index.html, manifest.webmanifest, sw.js and icon.svg to the root of an HTTPS static website. Ensure the host serves manifest.webmanifest as application/manifest+json (or application/json) and sw.js from the same origin. Service workers require HTTPS (localhost is allowed for testing).

NOT A PLAY STORE APK
A native APK requires an Android build toolchain, package signing and device testing. This environment did not produce or sign an APK. This PWA can be installed from Chrome once hosted over HTTPS.
