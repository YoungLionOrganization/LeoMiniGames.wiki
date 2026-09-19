# Kepercayaan dan keamanan — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Konten RCC eksternal dianggap tidak tepercaya sampai divalidasi. Host memeriksa namespace, capabilities, dan publisher trust; Native/L3 tetap menjadi jalur terpisah dengan tingkat kepercayaan tinggi.

## Jangkar kontrak v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Referensi teknis kanonis

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Halaman inti terkait

- [Arsitektur](ID-Architecture)
- [Paket dan SDK](ID-Package-SDK)
- [Build dan pemecahan masalah](ID-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
