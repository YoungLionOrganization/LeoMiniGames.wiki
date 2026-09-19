# Geliştirici Rehberi — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Oyun/mod geliştiricileri ikinci bir save, tema, i18n, audio veya lifecycle sistemi kurmak yerine host servislerini kullanmalıdır. Legacy paketler çalışmaya devam eder; modern paketler API ve capability gereksinimleri bildirebilir.

## v0.7.0 sözleşme sabitleri

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Kanonik teknik referanslar

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## İlgili temel sayfalar

- [Paket ve SDK](TR-Package-SDK)
- [Tema ve Yerelleştirme](TR-Theme-Localization)
- [Kayıt ve Yaşam Döngüsü](TR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
