# Themes & Lokalisierung — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Der Host verwaltet genau ein Theme und einen Lokalisierungsfluss. Moderne Inhalte verwenden semantische Theme-Aliase und GameI18n-Fallbacks für sichere Laufzeitwechsel.

## v0.7.0-Vertragsanker

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Kanonische technische Referenzen

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Verwandte Kernseiten

- [Entwicklerhandbuch](DE-Developer-Guide)
- [Benutzerhandbuch](DE-User-Guide)
- [Speichern & Lebenszyklus](DE-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
