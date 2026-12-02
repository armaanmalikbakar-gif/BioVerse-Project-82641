BIOVERSE MVP — Enhanced Build

Included:
- Hindi/English biodiversity discovery interface
- Searchable sample catalogue (8 example entries)
- Category browsing and species details
- Improved empty states: no unrelated results are substituted
- Keyboard-friendly results and Escape-to-close modal
- PWA manifest, app icon and versioned service-worker cache

Run:
1. Extract the ZIP.
2. Open index.html for a basic preview.
3. For PWA install and offline testing, serve the folder over localhost or HTTPS.

Limitations:
- This is an MVP with eight sample species, not a complete verified scientific database.
- BioVerse AI is a demo response feature, not a live AI model.
- No live research feed, image identification, accounts or cloud sync.
- External Unsplash images require internet access.
- This is not yet production-ready and no Android APK is included.

Before public launch:
- Verify facts and add authoritative citations and update dates.
- Add a secure backend for AI/API calls; never expose secret keys in client code.
- Confirm image licensing, privacy and security requirements.
- Test accessibility, performance and offline behaviour on real devices.
- Package and test an Android APK using an Android build workflow.

Files: index.html (app), sw.js (cache), manifest.webmanifest (PWA), icon.svg (icon).
