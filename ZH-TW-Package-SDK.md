# 套件與 SDK — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

一般可下載遊戲與 mod 繼續使用 rcc-v1。Modern package 使用標準 resource prefix 與可選 v0.7 metadata；manifest 不能自行授予 Verified、Official 或 Native/L3。

## v0.7.0 契約錨點

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## 權威技術參考

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## 相關核心頁面

- [開發者指南](ZH-TW-Developer-Guide)
- [架構](ZH-TW-Architecture)
- [信任與安全](ZH-TW-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
