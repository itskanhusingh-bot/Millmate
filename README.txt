MILLMATE v1.0 — ANDROID TESTING GUIDE

CONTENTS
- index.html: the working app
- manifest.webmanifest: installable web app settings
- service-worker.js: offline caching
- icon.svg: app icon

QUICKEST TEST ON ANDROID (no installation or account needed)
1. Extract this ZIP on a computer or Android file manager.
2. Open index.html in Chrome.
3. Test the six calculator tabs. Some browsers restrict local-file service workers, so offline/install support may not work from a file:// address.

RECOMMENDED INSTALLABLE TEST
1. Upload the extracted files to a free static host that supports HTTPS (for example, a GitHub Pages repository).
2. Open the resulting HTTPS website in Chrome on Android.
3. Tap Chrome menu (three dots) > Install app or Add to Home screen.
4. Launch MillMate from the new home-screen icon.
5. After the first successful load, switch on Airplane mode and reopen it to test offline caching.

IMPORTANT
- Stock records are saved only in the browser storage on that device. Clearing browser data may erase them.
- This is a first prototype, not a validated process-control instrument.
- PPM formula assumes a water-like stream where 1 ppm is approximately 1 mg/L.
- Calculations return active chemical mass. If using a diluted commercial product, adjust for active content/purity separately.
- Tank volume assumes simple geometry and dimensions are internal liquid dimensions; it does not account for dead volume, freeboard, internals or irregular shapes.
- Verify calculations and operating decisions with site procedures and chemical supplier guidance.
