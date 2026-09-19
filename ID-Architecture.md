# Arsitektur — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Arsitektur v0.7.0 memisahkan shell, Game Host, runtime QML eksternal, dan layanan host dengan scope per game. Kompatibilitas lama dijaga melalui adapter dan negosiasi paket, bukan akses host tanpa batas.

## Jangkar kontrak v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Referensi teknis kanonis

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Halaman inti terkait

- [Panduan pengembang](ID-Developer-Guide)
- [Paket dan SDK](ID-Package-SDK)
- [Kepercayaan dan keamanan](ID-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
