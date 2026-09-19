# Confianza y seguridad — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

El contenido RCC externo se considera no confiable hasta ser validado. El host valida namespaces, capabilities y confianza del publisher, y mantiene Native/L3 como una ruta separada de mayor confianza.

## Puntos contractuales de v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Referencias técnicas canónicas

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Páginas principales relacionadas

- [Arquitectura](ES-Architecture)
- [Paquetes y SDK](ES-Package-SDK)
- [Compilación y solución de problemas](ES-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
