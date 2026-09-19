# Mimari — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

v0.7.0 mimarisi shell, Game Host, harici QML çalışma zamanı ve oyun kapsamlı host servislerini ayırır. Geriye dönük uyumluluk, sınırsız host erişimini geri vermek yerine adapter ve paket negotiation ile sağlanır.

## v0.7.0 sözleşme sabitleri

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Kanonik teknik referanslar

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## İlgili temel sayfalar

- [Geliştirici Rehberi](TR-Developer-Guide)
- [Paket ve SDK](TR-Package-SDK)
- [Güven ve Güvenlik](TR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
