# Package & SDK — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

Normal downloadable games/mods keep the rcc-v1 package format. Modern packages use the canonical resource prefix and optional v0.7 metadata; trust, verification and Native/L3 authority never come from self-declared manifest values.

## v0.7.0 contract anchors

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Canonical technical references

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Related core pages

- [Developer Guide](EN-Developer-Guide)
- [Architecture](EN-Architecture)
- [Trust & Security](EN-Trust-Security)
