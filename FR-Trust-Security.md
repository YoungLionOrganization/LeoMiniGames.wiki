# Confiance et sécurité — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

Le contenu RCC externe est non fiable jusqu’à validation. Le host contrôle namespaces, capabilities et trust publisher, expose des services limités et conserve Native/L3 dans une voie séparée à forte confiance.

## Points contractuels v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Références techniques canoniques

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Pages principales associées

- [Architecture](FR-Architecture)
- [Paquets et SDK](FR-Package-SDK)
- [Build et dépannage](FR-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
