# Gói và SDK — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Game và mod tải xuống vẫn dùng rcc-v1. Gói hiện đại dùng resource prefix chuẩn và metadata v0.7 tùy chọn; manifest không thể tự cấp Verified, Official hay Native/L3.

## Mốc hợp đồng v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Tham chiếu kỹ thuật chuẩn

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Trang cốt lõi liên quan

- [Hướng dẫn nhà phát triển](VI-Developer-Guide)
- [Kiến trúc](VI-Architecture)
- [Tin cậy và bảo mật](VI-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
