# Developer Guide — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

Game and mod authors should build on the host service layer instead of inventing second save, theme, localization, audio or lifecycle systems. Legacy packages remain valid, while modern packages can declare API and capability requirements.

## v0.7.0 contract anchors

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Canonical technical references

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Related core pages

- [Package & SDK](EN-Package-SDK)
- [Themes & Localization](EN-Theme-Localization)
- [Save & Lifecycle](EN-Save-Lifecycle)
