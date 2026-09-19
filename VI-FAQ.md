# FAQ — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

FAQ này trả lời các câu hỏi thường gặp về compatibility, save, theme, trust, audio, package và validation của v0.7.0.

## Mốc hợp đồng v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Tham chiếu kỹ thuật chuẩn

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Trang cốt lõi liên quan

- [Hướng dẫn người dùng](VI-User-Guide)
- [Hướng dẫn nhà phát triển](VI-Developer-Guide)
- [Build và khắc phục sự cố](VI-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
