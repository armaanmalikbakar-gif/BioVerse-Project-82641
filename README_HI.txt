BIOVERSE — LIVE BIODIVERSITY WEB APP

Current implementation
- English-first, responsive website with a gray/silver visual theme and dark mode.
- Six homepage categories: Animals, Birds, Marine Life, Insects, Microbes and MORE.
- Live taxonomic search through the GBIF API (no bundled example species).
- Accepted-name search, category filtering, rank filter and pagination.
- Taxon detail view: scientific name, hierarchy, English vernacular name when supplied, rank, kingdom, family, genus, IUCN category when supplied, GBIF occurrence-record count, descriptions, distributions and references when GBIF has those fields.
- Image lookup from GBIF occurrence records. The UI only displays image records whose licence string indicates CC0 or CC BY 4.0; individual credits/licences are shown in the detail view when supplied.
- Device-local saved taxa and theme preference.
- Progressive Web App manifest and service-worker cache for the application shell.

Live data source
- GBIF API: https://api.gbif.org/
- API reference: https://techdocs.gbif.org/en/openapi/
- GBIF says its Taxon API replaces the deprecated Species API. The current implementation uses GBIF's stable v1 species/taxon-name and occurrence endpoints and should be migrated to the current Taxon API before a long-term production release.
- GBIF API results can omit fields when the source checklist does not provide them. Missing values are displayed as unavailable rather than invented.
- Image licences and attribution vary by occurrence record. Always retain the record-level licence and credit information.

Important scope — not complete production release yet
- No account creation, sign-in, cloud database or cross-device synchronisation.
- Saved taxa currently remain in the browser on the current device.
- No live AI assistant, image identification, editorial research feed, conservation maps or species comparison yet.
- Hindi UI translation is not currently connected; the interface is English.
- Marine habitat filtering and taxonomy group coverage depend on the GBIF Backbone data and need live end-to-end testing.
- This static GitHub Pages deployment has no private server-side secrets or API keys. Do not add private AI/API credentials to client-side files.
- BIOVERSE must not use the separate Firebase project created for Friends Book. A different backend decision and configuration are required before cloud accounts/database features can be built.

Local development
1. Clone or download this repository.
2. Serve the repository root over localhost (for example, with any static HTTP server).
3. Open the local URL in a modern browser.
4. Search a scientific name or choose one of the six categories. An internet connection is required for live GBIF records and photos.

Deployment
- GitHub Actions workflow: .github/workflows/pages.yml
- Published site: https://armaanmalikbakar-gif.github.io/BioVerse-Project-82641/

Before describing BIOVERSE as complete
- Migrate taxon data calls to the current GBIF Taxon API.
- Add and verify a proper cloud database/authentication provider without reusing the Friends Book Firebase project.
- Complete real-device functional, accessibility, privacy, performance and offline tests.
- Add the remaining requested features using real integrations, never fake/demo responses.
