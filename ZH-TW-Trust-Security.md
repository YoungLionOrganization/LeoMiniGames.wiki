# 信任與安全 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

外部 RCC content 在驗證前視為不可信。Host 驗證 namespace、capabilities 與 publisher trust；Native/L3 保持獨立的高信任路徑。

## v0.7.0 契約錨點

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 權威技術參考

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 相關核心頁面

- [架構](ZH-TW-Architecture)
- [套件與 SDK](ZH-TW-Package-SDK)
- [建置與疑難排解](ZH-TW-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
