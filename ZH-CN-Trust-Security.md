# 信任与安全 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

外部 RCC content 在验证前视为不可信。Host 验证 namespace、capabilities 与 publisher trust；Native/L3 保持为独立的高信任路径。

## v0.7.0 合约锚点

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 权威技术参考

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 相关核心页面

- [架构](ZH-CN-Architecture)
- [包与 SDK](ZH-CN-Package-SDK)
- [构建与故障排查](ZH-CN-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
