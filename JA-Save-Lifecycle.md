# セーブとライフサイクル — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

ゲーム状態は QSettings ではなく GameSave に保存します。v0.7 はサイズ制限付き CBOR、SHA-256、atomic write、backup、順序付き migration、lifecycle 境界での forced save を使用します。

## v0.7.0 契約アンカー

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## 正規の技術リファレンス

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## 関連コアページ

- [開発者ガイド](JA-Developer-Guide)
- [信頼とセキュリティ](JA-Trust-Security)
- [FAQ](JA-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
