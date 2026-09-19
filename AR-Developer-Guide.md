# دليل المطور — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

ينبغي لمطوري الألعاب/mod استخدام خدمات host بدلاً من إنشاء أنظمة مكررة للحفظ والثيم وi18n والصوت وlifecycle. تبقى الحزم القديمة صالحة ويمكن للحزم الحديثة إعلان متطلبات API/capability.

## مرتكزات عقد v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## المراجع التقنية المعتمدة

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## الصفحات الأساسية المرتبطة

- [الحزم و SDK](AR-Package-SDK)
- [الثيمات والترجمة](AR-Theme-Localization)
- [الحفظ ودورة الحياة](AR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
