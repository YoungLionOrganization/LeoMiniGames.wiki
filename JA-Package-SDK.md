# パッケージとSDK — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

通常の配布ゲーム/mod は rcc-v1 を維持します。Modern package は標準 resource prefix と任意の v0.7 metadata を使用し、manifest 自身が Verified、Official、Native/L3 権限を付与することはできません。

## v0.7.0 契約アンカー

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## 正規の技術リファレンス

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## 関連コアページ

- [開発者ガイド](JA-Developer-Guide)
- [アーキテクチャ](JA-Architecture)
- [信頼とセキュリティ](JA-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
