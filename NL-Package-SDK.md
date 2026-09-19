# Pakketten en SDK — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

Downloadbare games en mods behouden rcc-v1. Moderne pakketten gebruiken de canonieke resource-prefix en optionele v0.7-metadata; een manifest kan zichzelf geen Verified, Official of Native/L3 geven.

## v0.7.0-contractankers

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Canonieke technische referenties

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Gerelateerde kernpagina’s

- [Ontwikkelaarshandleiding](NL-Developer-Guide)
- [Architectuur](NL-Architecture)
- [Vertrouwen en beveiliging](NL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
