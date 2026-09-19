# 開發者指南 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

遊戲/mod 作者應使用 host service，而不是重複建立 save、theme、i18n、audio 或 lifecycle 系統。Legacy package 仍有效，modern package 可宣告 API/capability 需求。

## v0.7.0 契約錨點

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## 權威技術參考

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## 相關核心頁面

- [套件與 SDK](ZH-TW-Package-SDK)
- [主題與在地化](ZH-TW-Theme-Localization)
- [存檔與生命週期](ZH-TW-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
