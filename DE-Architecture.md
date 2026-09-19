# Architektur — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Die v0.7.0-Architektur trennt Shell, Game Host, externe QML-Laufzeit und spielbezogene Host-Dienste. Abwärtskompatibilität wird über Adapter und Paket-Aushandlung statt über unbeschränkten Host-Zugriff erreicht.

## v0.7.0-Vertragsanker

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Kanonische technische Referenzen

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Verwandte Kernseiten

- [Entwicklerhandbuch](DE-Developer-Guide)
- [Paket & SDK](DE-Package-SDK)
- [Vertrauen & Sicherheit](DE-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
