# Penyimpanan dan lifecycle — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

State game disimpan melalui GameSave, bukan QSettings. v0.7 memakai save CBOR terbatas dengan SHA-256, atomic write, backup, migration berurutan, dan forced save pada batas lifecycle.

## Jangkar kontrak v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Referensi teknis kanonis

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Halaman inti terkait

- [Panduan pengembang](ID-Developer-Guide)
- [Kepercayaan dan keamanan](ID-Trust-Security)
- [FAQ](ID-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
