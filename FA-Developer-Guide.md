# راهنمای توسعه‌دهنده — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

سازندگان game/mod باید به‌جای ساخت سیستم‌های موازی save، theme، i18n، audio و lifecycle از host serviceها استفاده کنند. Legacy package معتبر می‌ماند و modern package می‌تواند نیازهای API/capability را اعلام کند.

## نقاط ثابت قرارداد v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## مرجع فنی کانونی

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## صفحه‌های اصلی مرتبط

- [بسته و SDK](FA-Package-SDK)
- [پوسته و بومی‌سازی](FA-Theme-Localization)
- [ذخیره و چرخه‌عمر](FA-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
