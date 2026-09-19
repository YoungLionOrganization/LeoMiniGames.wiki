# الحزم و SDK — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

تحتفظ الألعاب وmods القابلة للتنزيل بتنسيق rcc-v1. تستخدم الحزم الحديثة resource prefix القياسي وmetadata اختيارية لـ v0.7؛ ولا يستطيع manifest منح نفسه Verified أو Official أو Native/L3.

## مرتكزات عقد v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## المراجع التقنية المعتمدة

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## الصفحات الأساسية المرتبطة

- [دليل المطور](AR-Developer-Guide)
- [المعمارية](AR-Architecture)
- [الثقة والأمان](AR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
