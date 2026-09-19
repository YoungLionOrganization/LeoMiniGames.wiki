# Paket och SDK — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

Nedladdningsbara spel och moddar behåller rcc-v1. Moderna paket använder kanoniskt resource prefix och valfri v0.7-metadata; manifest kan inte själv ge Verified, Official eller Native/L3.

## v0.7.0-kontraktsankare

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanoniska tekniska referenser

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Relaterade kärnsidor

- [Utvecklarguide](SV-Developer-Guide)
- [Arkitektur](SV-Architecture)
- [Förtroende och säkerhet](SV-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
