# Fiducia e sicurezza — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

Il contenuto RCC esterno è considerato non affidabile fino alla validazione. L’host controlla namespace, capability e publisher trust; Native/L3 rimane un percorso separato ad alta fiducia.

## Punti fermi del contratto v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Riferimenti tecnici canonici

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Pagine principali correlate

- [Architettura](IT-Architecture)
- [Pacchetti e SDK](IT-Package-SDK)
- [Build e risoluzione problemi](IT-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
