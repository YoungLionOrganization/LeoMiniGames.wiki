# Vertrouwen en beveiliging — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

Externe RCC-content geldt als onvertrouwd tot validatie. De host controleert namespace, capabilities en publisher trust; Native/L3 blijft een apart hoog-vertrouwenspad.

## v0.7.0-contractankers

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Canonieke technische referenties

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Gerelateerde kernpagina’s

- [Architectuur](NL-Architecture)
- [Pakketten en SDK](NL-Package-SDK)
- [Build en probleemoplossing](NL-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
