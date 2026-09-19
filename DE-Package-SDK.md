# Paket & SDK — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Normale herunterladbare Spiele und Mods behalten das Format rcc-v1. Moderne Pakete verwenden den kanonischen Ressourcenpräfix und optionale v0.7-Metadaten; Trust, Verifizierung und Native/L3-Rechte stammen nie aus selbst deklarierten Manifestwerten.

## v0.7.0-Vertragsanker

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanonische technische Referenzen

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Verwandte Kernseiten

- [Entwicklerhandbuch](DE-Developer-Guide)
- [Architektur](DE-Architecture)
- [Vertrauen & Sicherheit](DE-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
