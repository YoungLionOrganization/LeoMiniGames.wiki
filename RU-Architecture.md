# Архитектура — LeoMiniGames v0.7.0

> **Русский · v0.7.0 core documentation**

Архитектура v0.7.0 разделяет оболочку, Game Host, внешний QML runtime и сервисы хоста с областью действия одной игры. Обратная совместимость обеспечивается адаптерами и согласованием пакетов, а не неограниченным доступом к хосту.

## Опорные контракты v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Канонические технические ссылки

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Связанные основные страницы

- [Руководство разработчика](RU-Developer-Guide)
- [Пакеты и SDK](RU-Package-SDK)
- [Доверие и безопасность](RU-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
