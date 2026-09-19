# FAQ — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

この FAQ は v0.7.0 で頻出する compatibility、save、theme、trust、audio、package、validation の疑問をまとめます。

## v0.7.0 契約アンカー

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## 正規の技術リファレンス

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 関連コアページ

- [ユーザーガイド](JA-User-Guide)
- [開発者ガイド](JA-Developer-Guide)
- [ビルドとトラブルシューティング](JA-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
