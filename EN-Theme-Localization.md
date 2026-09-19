# Themes & Localization — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

The host owns one theme and one localization flow. Modern content consumes semantic theme aliases and GameI18n fallbacks so runtime theme/language changes, long translations and platform presentation remain manageable.

## v0.7.0 contract anchors

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Canonical technical references

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Related core pages

- [Developer Guide](EN-Developer-Guide)
- [User Guide](EN-User-Guide)
- [Save & Lifecycle](EN-Save-Lifecycle)
