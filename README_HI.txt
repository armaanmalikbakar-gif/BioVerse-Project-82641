BIOVERSE — LIVE BIODIVERSITY WEBSITE

Current implementation
- Responsive gray/silver interface with dark and light themes.
- English is the first-visit default. A language selector offers English, Hindi, Bengali, Spanish, French, German, Arabic, Portuguese, Chinese, Japanese and Russian. Selected language is stored on this device. Interface translation is partial; not every dynamic message or GBIF-provided description is translated.
- Six homepage categories: Animals, Birds, Marine Life, Plants, Insects and Microbes, shown in a three-column desktop grid and responsive mobile layout.
- A separate More Categories directory with 32 topics, including all six main categories and additional animal groups, microbes, plants, fungi, extinct life, fossils, genetics, evolution and ecosystems.
- A catalogue Refresh control reloads the currently selected GBIF taxonomy filter. Categories with supported GBIF higher-taxon keys use live accepted-name records; marine life uses the GBIF marine-habitat filter; broader educational topics use a name search where possible.
- Live taxonomic search and category filters using GBIF public data; no bundled demo species.
- Accepted-name search, rank filter and pagination.
- Taxon details can include scientific classification, English vernacular name, descriptions, distributions, references, IUCN category and occurrence counts when GBIF supplies them.
- Occurrence records link to GBIF. Image retrieval filters for CC0 / CC BY 4.0 licence labels and displays available credit/licence information.
- Saved taxa and theme/language preferences are stored locally on the current device.
- Basic PWA manifest and service-worker application-shell caching.

Data source and limitations
- GBIF API: https://api.gbif.org/
- Official API reference: https://techdocs.gbif.org/en/openapi/
- The current code still uses GBIF Species API endpoints. GBIF documents the Taxon API as the replacement for the deprecated Species API; migration and regression testing remain required.
- Data fields, descriptions, images and licences depend on the underlying checklist/occurrence publisher. Missing data is not fabricated.
- Marine habitat and higher-taxon category filters require live validation across taxa. Broad topics such as DNA, evolution, fossils and ecosystems are educational subjects rather than single taxonomic groups, so their results use a text search and may not represent a complete species catalogue.

Not yet a complete production platform
- No user registration, sign-in, cloud database or cross-device synchronisation.
- Saved taxa are local to the browser/device only.
- No connected AI assistant, species comparison, interactive distribution maps, full research feed or image identification.
- Newly added or newly indexed taxa can appear when the relevant category is refreshed after GBIF updates its Backbone Taxonomy. This is on-demand refresh, not an instant notification feed; GBIF coverage and update timing vary by taxon and contributing checklist.
- Full translation coverage, accessibility, privacy, performance, security and real-device end-to-end testing remain outstanding.
- The website is a static GitHub Pages app. Never place private API credentials in browser JavaScript.
- BIOVERSE must not use the separate Firebase project created for Friends Book. A separate backend decision/configuration is required for cloud features.

Local development
1. Clone or download the repository.
2. Serve the repository root using a local static web server.
3. Open the local URL in a modern browser.
4. Use an internet connection for live GBIF records and images.

Deployment
- GitHub Pages site: https://armaanmalikbakar-gif.github.io/BioVerse-Project-82641/
- Repository: https://github.com/armaanmalikbakar-gif/BioVerse-Project-82641

Production release checklist
- Migrate to the current GBIF Taxon API and regression-test every data view.
- Configure a separate secure backend for accounts/cloud data only after the owner selects and configures a provider.
- Implement remaining requested features.
- Complete browser/device, accessibility, privacy, security and performance testing.
- Do not describe this current build as production-complete until those items are verified.
