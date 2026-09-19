# 開発者ガイド — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

ゲーム/mod 開発者は独自の save、theme、i18n、audio、lifecycle システムを重複実装せず、host service を利用します。Legacy package は維持され、modern package は API/capability 要件を宣言できます。

## v0.7.0 契約アンカー

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## 正規の技術リファレンス

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## 関連コアページ

- [パッケージとSDK](JA-Package-SDK)
- [テーマとローカライズ](JA-Theme-Localization)
- [セーブとライフサイクル](JA-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
