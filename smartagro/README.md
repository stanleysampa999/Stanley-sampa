# SmartAgro App demo

Farm monitoring app for the SmartAgro Multipurpose Cooperative, Zambia. Phase 1: trees, crops and livestock. Soils come in Phase 2.

Live: https://smartagro-app-demo.netlify.app (hosted on Netlify from this folder)

- Opens with an example farm so visitors can try every screen. Examples can be removed in Settings.
- Records are saved on the visitor's own device only.
- Live weather: "Use my location" asks for location and shows the 7-day forecast from Open-Meteo (CC BY 4.0); "Use farm location" works without sharing location.
- Front page: a short teaser about SmartAgro with Sign in, Forgot password and Create new account up front (not active yet: member accounts open soon), and an "Explore the demo" button. It shows on the first open of each visit; Menu → Sign in brings it back.
- Menu lists the four modules (ASP diagnostics, Farm management, ASP training, Community support) as well as the bottom bar.
- Language: English. Bemba, Nyanja, Tonga, Lozi, Kaonde, Lunda and Luvale are listed as coming, each once native speakers have checked the translation.
- Installable: "Install app" (Android/Chrome) or Share → Add to Home Screen (iPhone). Works offline after the first visit.

Files: `index.html` (the whole app), `manifest.webmanifest` and `icons/` (home-screen app), `sw.js` (offline cache).
