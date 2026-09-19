# Trust & Security — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

External RCC content is treated as untrusted application content. The host validates namespaces, capabilities and trusted publisher metadata, exposes scoped services, and keeps reviewed Native/L3 on a separate higher-trust path.

## v0.7.0 contract anchors

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Canonical technical references

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Related core pages

- [Architecture](EN-Architecture)
- [Package & SDK](EN-Package-SDK)
- [Build & Troubleshooting](EN-Build-Troubleshooting)
