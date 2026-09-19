# الثيمات والترجمة — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

يدير host ثيماً نشطاً واحداً ومسار localization واحداً. يستخدم المحتوى الحديث semantic aliases وGameI18n لتغيير اللغة والثيم بأمان أثناء runtime.

## مرتكزات عقد v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## المراجع التقنية المعتمدة

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## الصفحات الأساسية المرتبطة

- [دليل المطور](AR-Developer-Guide)
- [دليل المستخدم](AR-User-Guide)
- [الحفظ ودورة الحياة](AR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
