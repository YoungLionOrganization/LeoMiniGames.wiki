# Довіра та безпека — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Зовнішній RCC-контент вважається недовіреним до перевірки. Host перевіряє namespace, capabilities і publisher trust; Native/L3 лишається окремим шляхом високої довіри.

## Опорні контракти v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Канонічні технічні посилання

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Пов’язані основні сторінки

- [Архітектура](UK-Architecture)
- [Пакети та SDK](UK-Package-SDK)
- [Збірка й усунення проблем](UK-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
