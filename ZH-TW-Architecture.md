# 架構 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

v0.7.0 架構分離 shell、Game Host、外部 QML runtime 與遊戲範圍 host service。向後相容透過 adapter 與 package negotiation 完成，而不是恢復無限制 host 存取。

## v0.7.0 契約錨點

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## 權威技術參考

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 相關核心頁面

- [開發者指南](ZH-TW-Developer-Guide)
- [套件與 SDK](ZH-TW-Package-SDK)
- [信任與安全](ZH-TW-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
