# Thema’s en lokalisatie — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

De host beheert één actief thema en één lokalisatiestroom. Moderne content gebruikt semantische aliases en GameI18n voor veilige runtime-wijzigingen van taal en thema.

## v0.7.0-contractankers

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Canonieke technische referenties

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Gerelateerde kernpagina’s

- [Ontwikkelaarshandleiding](NL-Developer-Guide)
- [Gebruikershandleiding](NL-User-Guide)
- [Opslaan en lifecycle](NL-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
