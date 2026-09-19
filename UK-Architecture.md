# Архітектура — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Архітектура v0.7.0 розділяє shell, Game Host, зовнішній QML runtime та ігрові host-сервіси. Зворотна сумісність забезпечується адаптерами й узгодженням пакетів, а не необмеженим доступом до host.

## Опорні контракти v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Канонічні технічні посилання

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Пов’язані основні сторінки

- [Посібник розробника](UK-Developer-Guide)
- [Пакети та SDK](UK-Package-SDK)
- [Довіра та безпека](UK-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
