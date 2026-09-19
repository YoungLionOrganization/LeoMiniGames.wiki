# Arkitektur — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

v0.7.0-arkitekturen skiljer shell, Game Host, extern QML-runtime och game-scoped hosttjänster. Bakåtkompatibilitet använder adapter och paketförhandling i stället för obegränsad hoståtkomst.

## v0.7.0-kontraktsankare

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Kanoniska tekniska referenser

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Relaterade kärnsidor

- [Utvecklarguide](SV-Developer-Guide)
- [Paket och SDK](SV-Package-SDK)
- [Förtroende och säkerhet](SV-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
