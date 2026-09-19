# 开发者指南 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

游戏/mod 作者应使用 host service，而不是重复建立 save、theme、i18n、audio 或 lifecycle 系统。Legacy package 继续有效，modern package 可声明 API/capability 要求。

## v0.7.0 合约锚点

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## 权威技术参考

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## 相关核心页面

- [包与 SDK](ZH-CN-Package-SDK)
- [主题与本地化](ZH-CN-Theme-Localization)
- [存档与生命周期](ZH-CN-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
