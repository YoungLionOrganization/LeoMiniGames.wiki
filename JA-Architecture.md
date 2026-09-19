# アーキテクチャ — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

v0.7.0 は shell、Game Host、外部 QML runtime、ゲーム単位の host service を分離します。後方互換性は無制限の host アクセスを戻すのではなく、adapter と package negotiation で実現します。

## v0.7.0 契約アンカー

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## 正規の技術リファレンス

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 関連コアページ

- [開発者ガイド](JA-Developer-Guide)
- [パッケージとSDK](JA-Package-SDK)
- [信頼とセキュリティ](JA-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
