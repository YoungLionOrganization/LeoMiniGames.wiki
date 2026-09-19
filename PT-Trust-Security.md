# Confiança e segurança — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

Conteúdo RCC externo é tratado como não confiável até ser validado. O host valida namespaces, capabilities e confiança do publisher; Native/L3 permanece um caminho separado de maior confiança.

## Âncoras do contrato v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Referências técnicas canônicas

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Páginas principais relacionadas

- [Arquitetura](PT-Architecture)
- [Pacotes e SDK](PT-Package-SDK)
- [Build e solução de problemas](PT-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
