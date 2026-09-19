# بسته و SDK — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

بازی‌ها و modهای دانلودی همچنان rcc-v1 هستند. Modern package از resource prefix استاندارد و metadata اختیاری v0.7 استفاده می‌کند؛ manifest نمی‌تواند به خود Verified، Official یا Native/L3 بدهد.

## نقاط ثابت قرارداد v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## مرجع فنی کانونی

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## صفحه‌های اصلی مرتبط

- [راهنمای توسعه‌دهنده](FA-Developer-Guide)
- [معماری](FA-Architecture)
- [اعتماد و امنیت](FA-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
