# Guida sviluppatore — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

Gli autori dovrebbero usare i servizi host anziché creare sistemi paralleli per save, tema, i18n, audio o lifecycle. I pacchetti legacy restano validi; quelli moderni possono dichiarare requisiti API/capability.

## Punti fermi del contratto v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Riferimenti tecnici canonici

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Pagine principali correlate

- [Pacchetti e SDK](IT-Package-SDK)
- [Temi e localizzazione](IT-Theme-Localization)
- [Salvataggio e ciclo di vita](IT-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
