# 包与 SDK — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

普通可下载游戏和 mod 继续使用 rcc-v1。Modern package 使用标准 resource prefix 和可选 v0.7 metadata；manifest 不能自行授予 Verified、Official 或 Native/L3 权限。

## v0.7.0 合约锚点

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## 权威技术参考

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## 相关核心页面

- [开发者指南](ZH-CN-Developer-Guide)
- [架构](ZH-CN-Architecture)
- [信任与安全](ZH-CN-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
