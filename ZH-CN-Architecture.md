# 架构 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

v0.7.0 架构将 shell、Game Host、外部 QML runtime 和按游戏隔离的 host service 分开。向后兼容通过 adapter 与 package negotiation 实现，而不是恢复无限制 host 访问。

## v0.7.0 合约锚点

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## 权威技术参考

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 相关核心页面

- [开发者指南](ZH-CN-Developer-Guide)
- [包与 SDK](ZH-CN-Package-SDK)
- [信任与安全](ZH-CN-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
