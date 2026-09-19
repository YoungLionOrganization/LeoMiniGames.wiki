# معماری — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

معماری v0.7.0 بین shell، Game Host، QML runtime خارجی و host serviceهای محدود به هر بازی جداسازی ایجاد می‌کند. سازگاری با adapter و package negotiation حفظ می‌شود، نه با دسترسی نامحدود به host.

## نقاط ثابت قرارداد v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## مرجع فنی کانونی

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## صفحه‌های اصلی مرتبط

- [راهنمای توسعه‌دهنده](FA-Developer-Guide)
- [بسته و SDK](FA-Package-SDK)
- [اعتماد و امنیت](FA-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
