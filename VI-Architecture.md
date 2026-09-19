# Kiến trúc — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Kiến trúc v0.7.0 tách shell, Game Host, QML runtime bên ngoài và các host service theo phạm vi game. Tương thích ngược dùng adapter và thương lượng gói thay vì cấp truy cập host không giới hạn.

## Mốc hợp đồng v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Tham chiếu kỹ thuật chuẩn

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Trang cốt lõi liên quan

- [Hướng dẫn nhà phát triển](VI-Developer-Guide)
- [Gói và SDK](VI-Package-SDK)
- [Tin cậy và bảo mật](VI-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
