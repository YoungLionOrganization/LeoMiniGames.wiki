# Utvecklarguide — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

Spel- och modutvecklare bör använda hosttjänster i stället för parallella system för save, theme, i18n, audio eller lifecycle. Legacy-paket förblir giltiga; moderna paket kan deklarera krav.

## v0.7.0-kontraktsankare

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Kanoniska tekniska referenser

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Relaterade kärnsidor

- [Paket och SDK](SV-Package-SDK)
- [Teman och lokalisering](SV-Theme-Localization)
- [Sparning och livscykel](SV-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
