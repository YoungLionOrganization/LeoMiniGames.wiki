# Förtroende och säkerhet — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

Externt RCC-innehåll behandlas som otillförlitligt tills det validerats. Host verifierar namespace, capabilities och publisher trust; Native/L3 är en separat högt betrodd väg.

## v0.7.0-kontraktsankare

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Kanoniska tekniska referenser

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Relaterade kärnsidor

- [Arkitektur](SV-Architecture)
- [Paket och SDK](SV-Package-SDK)
- [Build och felsökning](SV-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
