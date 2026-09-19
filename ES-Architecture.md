# Arquitectura — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

La arquitectura de v0.7.0 separa la shell, Game Host, el runtime QML externo y los servicios del host limitados al juego. La compatibilidad se mantiene mediante adaptadores y negociación, no devolviendo acceso irrestricto.

## Puntos contractuales de v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Referencias técnicas canónicas

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Páginas principales relacionadas

- [Guía para desarrolladores](ES-Developer-Guide)
- [Paquetes y SDK](ES-Package-SDK)
- [Confianza y seguridad](ES-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
