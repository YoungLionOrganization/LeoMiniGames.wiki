# Architecture — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

L’architecture v0.7.0 sépare le shell, Game Host, le runtime QML externe et les services du host limités au jeu. La compatibilité repose sur des adaptateurs et la négociation plutôt que sur un accès host illimité.

## Points contractuels v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Références techniques canoniques

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Pages principales associées

- [Guide développeur](FR-Developer-Guide)
- [Paquets et SDK](FR-Package-SDK)
- [Confiance et sécurité](FR-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
