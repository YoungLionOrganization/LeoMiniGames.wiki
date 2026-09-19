# Lưu và vòng đời — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Trạng thái game được lưu bằng GameSave, không phải QSettings. v0.7 dùng save CBOR giới hạn có SHA-256, atomic write, backup, migration theo thứ tự và forced save tại các ranh giới lifecycle.

## Mốc hợp đồng v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Tham chiếu kỹ thuật chuẩn

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Trang cốt lõi liên quan

- [Hướng dẫn nhà phát triển](VI-Developer-Guide)
- [Tin cậy và bảo mật](VI-Trust-Security)
- [FAQ](VI-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
