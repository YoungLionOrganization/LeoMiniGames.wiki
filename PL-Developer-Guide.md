# Przewodnik dewelopera — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Autorzy gier/modów powinni korzystać z usług hosta zamiast budować drugie systemy save, theme, i18n, audio lub lifecycle. Pakiety legacy pozostają ważne; nowoczesne mogą deklarować wymagania.

## Kotwice kontraktu v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Kanoniczne referencje techniczne

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Powiązane strony główne

- [Pakiety i SDK](PL-Package-SDK)
- [Motywy i lokalizacja](PL-Theme-Localization)
- [Zapisy i cykl życia](PL-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
