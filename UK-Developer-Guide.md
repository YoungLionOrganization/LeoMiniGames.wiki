# Посібник розробника — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Автори ігор/mod повинні використовувати host-сервіси замість дублювання save, theme, i18n, audio чи lifecycle. Legacy-пакети лишаються валідними, сучасні можуть декларувати вимоги.

## Опорні контракти v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Канонічні технічні посилання

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Пов’язані основні сторінки

- [Пакети та SDK](UK-Package-SDK)
- [Теми й локалізація](UK-Theme-Localization)
- [Збереження та життєвий цикл](UK-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
