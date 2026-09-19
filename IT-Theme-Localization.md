# Temi e localizzazione — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

L’host gestisce un solo tema attivo e un flusso di localizzazione. I contenuti moderni usano alias semantici e GameI18n per cambi lingua/tema affidabili a runtime.

## Punti fermi del contratto v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Riferimenti tecnici canonici

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Pagine principali correlate

- [Guida sviluppatore](IT-Developer-Guide)
- [Guida utente](IT-User-Guide)
- [Salvataggio e ciclo di vita](IT-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
