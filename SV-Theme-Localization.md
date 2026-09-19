# Teman och lokalisering — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

Host hanterar ett aktivt tema och ett lokaliseringsflöde. Modernt innehåll använder semantiska aliases och GameI18n för säkra språk- och temabyten i runtime.

## v0.7.0-kontraktsankare

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Kanoniska tekniska referenser

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Relaterade kärnsidor

- [Utvecklarguide](SV-Developer-Guide)
- [Användarguide](SV-User-Guide)
- [Sparning och livscykel](SV-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
