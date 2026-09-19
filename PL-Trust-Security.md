# Zaufanie i bezpieczeństwo — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Zewnętrzna treść RCC jest niezaufana do czasu walidacji. Host sprawdza namespace, capabilities i publisher trust; Native/L3 pozostaje osobną ścieżką wyższego zaufania.

## Kotwice kontraktu v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Kanoniczne referencje techniczne

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Powiązane strony główne

- [Architektura](PL-Architecture)
- [Pakiety i SDK](PL-Package-SDK)
- [Build i rozwiązywanie problemów](PL-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
