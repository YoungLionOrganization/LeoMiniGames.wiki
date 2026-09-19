# Теми й локалізація — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Host керує однією активною темою й одним потоком локалізації. Сучасний контент використовує семантичні aliases і GameI18n для безпечної зміни мови/теми під час роботи.

## Опорні контракти v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Канонічні технічні посилання

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Пов’язані основні сторінки

- [Посібник розробника](UK-Developer-Guide)
- [Посібник користувача](UK-User-Guide)
- [Збереження та життєвий цикл](UK-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
