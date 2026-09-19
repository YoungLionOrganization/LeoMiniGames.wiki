# Ontwikkelaarshandleiding — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

Game- en modmakers horen hostservices te hergebruiken in plaats van parallelle save-, theme-, i18n-, audio- of lifecycle-systemen te bouwen. Legacy-pakketten blijven geldig; moderne pakketten kunnen eisen declareren.

## v0.7.0-contractankers

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Canonieke technische referenties

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Gerelateerde kernpagina’s

- [Pakketten en SDK](NL-Package-SDK)
- [Thema’s en lokalisatie](NL-Theme-Localization)
- [Opslaan en lifecycle](NL-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
