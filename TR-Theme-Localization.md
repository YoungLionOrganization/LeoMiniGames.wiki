# Tema ve Yerelleştirme — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Host tek bir tema ve yerelleştirme akışını yönetir. Modern içerik semantic theme aliasları ve GameI18n fallback zincirini kullanarak runtime dil/tema değişimini ve uzun çevirileri daha güvenli yönetir.

## v0.7.0 sözleşme sabitleri

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Kanonik teknik referanslar

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## İlgili temel sayfalar

- [Geliştirici Rehberi](TR-Developer-Guide)
- [Kullanıcı Rehberi](TR-User-Guide)
- [Kayıt ve Yaşam Döngüsü](TR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
