# Paket ve SDK — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Normal indirilebilir oyun ve modlar rcc-v1 biçimini korur. Modern paketler kanonik resource prefix ve isteğe bağlı v0.7 metadata kullanır; Verified, Official veya Native/L3 yetkisi manifest içinden kendi kendine verilemez.

## v0.7.0 sözleşme sabitleri

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanonik teknik referanslar

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## İlgili temel sayfalar

- [Geliştirici Rehberi](TR-Developer-Guide)
- [Mimari](TR-Architecture)
- [Güven ve Güvenlik](TR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
