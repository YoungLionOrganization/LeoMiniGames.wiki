# 信頼とセキュリティ — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

外部 RCC content は検証されるまで信頼されません。Host は namespace、capability、publisher trust を検証し、Native/L3 を別の高信頼経路として扱います。

## v0.7.0 契約アンカー

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 正規の技術リファレンス

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 関連コアページ

- [アーキテクチャ](JA-Architecture)
- [パッケージとSDK](JA-Package-SDK)
- [ビルドとトラブルシューティング](JA-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
