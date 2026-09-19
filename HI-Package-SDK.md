# पैकेज और SDK — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

Downloadable games/mods rcc-v1 format रखते हैं। Modern packages canonical resource prefix और optional v0.7 metadata उपयोग करते हैं; manifest खुद को Verified, Official या Native/L3 authority नहीं दे सकता।

## v0.7.0 अनुबंध आधार

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## कैनोनिकल तकनीकी संदर्भ

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## संबंधित मुख्य पेज

- [डेवलपर गाइड](HI-Developer-Guide)
- [आर्किटेक्चर](HI-Architecture)
- [विश्वास और सुरक्षा](HI-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
