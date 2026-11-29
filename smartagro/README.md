# SmartAgro App demo

Farm monitoring app for the SmartAgro Multipurpose Cooperative, Zambia. Phase 1: trees, crops and livestock. Soils come in Phase 2.

Live: https://smartagro-app-demo.netlify.app (hosted on Netlify from this folder)

- Opens with an example farm so visitors can try every screen. Examples can be removed in Settings.
- Records are saved on the visitor's own device only.
- Live weather: "Use my location" asks for location and shows the 7-day forecast from Open-Meteo (CC BY 4.0); "Use farm location" works without sharing location.
- Member sign-in screen is in place but not active yet (Menu → Sign in, and Settings).
- Installable: "Install app" (Android/Chrome) or Share → Add to Home Screen (iPhone). Works offline after the first visit.

Files: `index.html` (the whole app), `manifest.webmanifest` and `icons/` (home-screen app), `sw.js` (offline cache).
