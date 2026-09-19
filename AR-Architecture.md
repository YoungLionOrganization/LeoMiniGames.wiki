# المعمارية — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

تفصل معمارية v0.7.0 بين shell و Game Host وبيئة QML الخارجية وخدمات host محددة النطاق للعبة. يتحقق التوافق عبر adapters والتفاوض على الحزم وليس عبر وصول غير محدود إلى host.

## مرتكزات عقد v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## المراجع التقنية المعتمدة

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## الصفحات الأساسية المرتبطة

- [دليل المطور](AR-Developer-Guide)
- [الحزم و SDK](AR-Package-SDK)
- [الثقة والأمان](AR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
