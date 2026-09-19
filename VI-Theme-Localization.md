# Chủ đề và bản địa hóa — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Host quản lý một theme đang hoạt động và một luồng bản địa hóa. Nội dung hiện đại dùng semantic aliases và GameI18n để đổi ngôn ngữ/theme khi runtime an toàn.

## Mốc hợp đồng v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Tham chiếu kỹ thuật chuẩn

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Trang cốt lõi liên quan

- [Hướng dẫn nhà phát triển](VI-Developer-Guide)
- [Hướng dẫn người dùng](VI-User-Guide)
- [Lưu và vòng đời](VI-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
