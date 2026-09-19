# 存檔與生命週期 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

遊戲狀態使用 GameSave 而不是 QSettings。v0.7 採用有界 CBOR、SHA-256、atomic write、backup、有序 migration，以及 lifecycle 邊界的 forced save。

## v0.7.0 契約錨點

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## 權威技術參考

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## 相關核心頁面

- [開發者指南](ZH-TW-Developer-Guide)
- [信任與安全](ZH-TW-Trust-Security)
- [常見問題](ZH-TW-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
