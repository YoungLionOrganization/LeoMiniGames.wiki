# Темы и локализация — LeoMiniGames v0.7.0

> **Русский · v0.7.0 core documentation**

Хост управляет одной активной темой и единым процессом локализации. Современный контент использует семантические alias и GameI18n для безопасной смены языка и темы во время работы.

## Опорные контракты v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Канонические технические ссылки

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Связанные основные страницы

- [Руководство разработчика](RU-Developer-Guide)
- [Руководство пользователя](RU-User-Guide)
- [Сохранения и жизненный цикл](RU-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
