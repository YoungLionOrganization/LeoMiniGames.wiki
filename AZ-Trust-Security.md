# Etibar və təhlükəsizlik — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

Xarici RCC məzmunu yoxlanana qədər etibarsız tətbiq məzmunu sayılır. Host namespace, capability və publisher trust məlumatını yoxlayır, scoped servislər verir və Native/L3 yolunu ayrıca yüksək etibar səviyyəsində saxlayır.

## v0.7.0 müqavilə dayaqları

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Kanonik texniki istinadlar

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Əlaqəli əsas səhifələr

- [Arxitektura](AZ-Architecture)
- [Paket və SDK](AZ-Package-SDK)
- [Build və problemlərin həlli](AZ-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
