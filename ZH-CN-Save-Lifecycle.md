# 存档与生命周期 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

游戏状态通过 GameSave 保存，而不是 QSettings。v0.7 使用有界 CBOR、SHA-256、atomic write、backup、有序 migration，以及 lifecycle 边界的 forced save。

## v0.7.0 合约锚点

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## 权威技术参考

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## 相关核心页面

- [开发者指南](ZH-CN-Developer-Guide)
- [信任与安全](ZH-CN-Trust-Security)
- [常见问题](ZH-CN-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
