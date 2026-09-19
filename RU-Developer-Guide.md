# Руководство разработчика — LeoMiniGames v0.7.0

> **Русский · v0.7.0 core documentation**

Авторы игр и модов должны использовать сервисы хоста вместо создания вторых систем сохранений, тем, i18n, аудио или lifecycle. Legacy-пакеты остаются допустимыми, а современные могут объявлять API/capability требования.

## Опорные контракты v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Канонические технические ссылки

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Связанные основные страницы

- [Пакеты и SDK](RU-Package-SDK)
- [Темы и локализация](RU-Theme-Localization)
- [Сохранения и жизненный цикл](RU-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
