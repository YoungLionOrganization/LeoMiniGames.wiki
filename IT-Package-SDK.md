# Pacchetti e SDK — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

Giochi e mod scaricabili mantengono rcc-v1. I pacchetti moderni usano il prefisso canonico e metadati v0.7 opzionali; un manifest non può autoassegnarsi Verified, Official o Native/L3.

## Punti fermi del contratto v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Riferimenti tecnici canonici

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Pagine principali correlate

- [Guida sviluppatore](IT-Developer-Guide)
- [Architettura](IT-Architecture)
- [Fiducia e sicurezza](IT-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
