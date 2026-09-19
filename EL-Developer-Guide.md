# Οδηγός προγραμματιστή — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Οι δημιουργοί game/mod πρέπει να χρησιμοποιούν host services αντί να χτίζουν δεύτερα συστήματα save, theme, i18n, audio ή lifecycle. Τα legacy packages παραμένουν έγκυρα και τα modern packages μπορούν να δηλώνουν απαιτήσεις.

## Σταθερά σημεία v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Κανονικές τεχνικές αναφορές

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Σχετικές βασικές σελίδες

- [Πακέτα και SDK](EL-Package-SDK)
- [Θέματα και τοπικοποίηση](EL-Theme-Localization)
- [Αποθήκευση και κύκλος ζωής](EL-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
