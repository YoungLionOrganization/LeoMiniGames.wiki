# Panduan pengembang — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Pembuat game/mod sebaiknya memakai layanan host daripada membuat sistem save, theme, i18n, audio, atau lifecycle kedua. Paket legacy tetap valid; paket modern dapat mendeklarasikan persyaratan API/capability.

## Jangkar kontrak v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Referensi teknis kanonis

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Halaman inti terkait

- [Paket dan SDK](ID-Package-SDK)
- [Tema dan lokalisasi](ID-Theme-Localization)
- [Penyimpanan dan lifecycle](ID-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
