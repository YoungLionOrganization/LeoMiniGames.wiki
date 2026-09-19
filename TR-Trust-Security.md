# Güven ve Güvenlik — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Harici RCC içerikleri doğrulanana kadar güvenilmeyen uygulama içeriğidir. Host namespace, capability ve publisher trust verisini doğrular, scoped servisler verir ve Native/L3 yolunu ayrı yüksek güven seviyesinde tutar.

## v0.7.0 sözleşme sabitleri

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Kanonik teknik referanslar

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## İlgili temel sayfalar

- [Mimari](TR-Architecture)
- [Paket ve SDK](TR-Package-SDK)
- [Derleme ve Sorun Giderme](TR-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
