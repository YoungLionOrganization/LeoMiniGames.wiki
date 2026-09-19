# Motywy i lokalizacja — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Host zarządza jednym aktywnym motywem i jednym przepływem lokalizacji. Nowoczesna treść używa semantycznych aliasów i GameI18n dla bezpiecznych zmian języka i motywu w runtime.

## Kotwice kontraktu v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Kanoniczne referencje techniczne

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Powiązane strony główne

- [Przewodnik dewelopera](PL-Developer-Guide)
- [Podręcznik użytkownika](PL-User-Guide)
- [Zapisy i cykl życia](PL-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
