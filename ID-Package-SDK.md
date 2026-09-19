# Paket dan SDK — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Game dan mod yang diunduh tetap memakai rcc-v1. Paket modern memakai resource prefix kanonik dan metadata v0.7 opsional; manifest tidak dapat memberi dirinya Verified, Official, atau Native/L3.

## Jangkar kontrak v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Referensi teknis kanonis

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Halaman inti terkait

- [Panduan pengembang](ID-Developer-Guide)
- [Arsitektur](ID-Architecture)
- [Kepercayaan dan keamanan](ID-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
