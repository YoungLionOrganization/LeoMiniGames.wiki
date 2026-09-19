# Paquetes y SDK — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

Los juegos y mods descargables conservan rcc-v1. Los paquetes modernos usan el prefijo canónico y metadatos opcionales de v0.7; un manifest no puede autoasignar confianza, verificación ni Native/L3.

## Puntos contractuales de v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Referencias técnicas canónicas

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Páginas principales relacionadas

- [Guía para desarrolladores](ES-Developer-Guide)
- [Arquitectura](ES-Architecture)
- [Confianza y seguridad](ES-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
