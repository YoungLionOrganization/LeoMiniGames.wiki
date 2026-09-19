# Hướng dẫn nhà phát triển — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Tác giả game/mod nên dùng host service thay vì tạo hệ thống save, theme, i18n, audio hoặc lifecycle riêng. Gói legacy vẫn hợp lệ; gói hiện đại có thể khai báo yêu cầu API/capability.

## Mốc hợp đồng v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Tham chiếu kỹ thuật chuẩn

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Trang cốt lõi liên quan

- [Gói và SDK](VI-Package-SDK)
- [Chủ đề và bản địa hóa](VI-Theme-Localization)
- [Lưu và vòng đời](VI-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
