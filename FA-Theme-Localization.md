# پوسته و بومی‌سازی — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

Host یک active theme و یک localization flow را مدیریت می‌کند. محتوای مدرن از semantic alias و GameI18n برای تغییر امن زبان و theme در runtime استفاده می‌کند.

## نقاط ثابت قرارداد v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## مرجع فنی کانونی

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## صفحه‌های اصلی مرتبط

- [راهنمای توسعه‌دهنده](FA-Developer-Guide)
- [راهنمای کاربر](FA-User-Guide)
- [ذخیره و چرخه‌عمر](FA-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
