# Entwicklerhandbuch — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Entwickler sollen die Host-Dienste nutzen, statt eigene parallele Systeme für Save, Theme, i18n, Audio oder Lifecycle zu bauen. Legacy-Pakete bleiben gültig; moderne Pakete können API- und Capability-Anforderungen deklarieren.

## v0.7.0-Vertragsanker

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Kanonische technische Referenzen

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Verwandte Kernseiten

- [Paket & SDK](DE-Package-SDK)
- [Themes & Lokalisierung](DE-Theme-Localization)
- [Speichern & Lebenszyklus](DE-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
