# Pakiety i SDK — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Pobieralne gry i mody zachowują rcc-v1. Nowoczesne pakiety używają kanonicznego prefiksu zasobów i opcjonalnych metadanych v0.7; manifest nie może sam nadać Verified, Official ani Native/L3.

## Kotwice kontraktu v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanoniczne referencje techniczne

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Powiązane strony główne

- [Przewodnik dewelopera](PL-Developer-Guide)
- [Architektura](PL-Architecture)
- [Zaufanie i bezpieczeństwo](PL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
