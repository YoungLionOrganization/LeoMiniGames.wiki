# Paquets et SDK — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

Les jeux et mods téléchargeables conservent rcc-v1. Les paquets modernes utilisent le préfixe de ressource canonique et des métadonnées v0.7 optionnelles ; un manifest ne peut pas s’accorder lui-même Verified, Official ou Native/L3.

## Points contractuels v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Références techniques canoniques

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Pages principales associées

- [Guide développeur](FR-Developer-Guide)
- [Architecture](FR-Architecture)
- [Confiance et sécurité](FR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
