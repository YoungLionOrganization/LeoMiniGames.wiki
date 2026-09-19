# Architectuur — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

De v0.7.0-architectuur scheidt shell, Game Host, externe QML-runtime en game-scoped hostservices. Compatibiliteit gebeurt via adapters en pakketonderhandeling, niet via onbeperkte hosttoegang.

## v0.7.0-contractankers

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Canonieke technische referenties

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Gerelateerde kernpagina’s

- [Ontwikkelaarshandleiding](NL-Developer-Guide)
- [Pakketten en SDK](NL-Package-SDK)
- [Vertrouwen en beveiliging](NL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
