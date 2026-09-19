# Vertrauen & Sicherheit — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Externe RCC-Inhalte gelten bis zur Validierung als nicht vertrauenswürdig. Namespace, Capabilities und Publisher-Trust werden geprüft; Native/L3 bleibt ein separater, höher vertrauenswürdiger Pfad.

## v0.7.0-Vertragsanker

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Kanonische technische Referenzen

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Verwandte Kernseiten

- [Architektur](DE-Architecture)
- [Paket & SDK](DE-Package-SDK)
- [Build & Fehlerbehebung](DE-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
