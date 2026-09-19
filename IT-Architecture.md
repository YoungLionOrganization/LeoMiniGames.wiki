# Architettura — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

L’architettura v0.7.0 separa shell, Game Host, runtime QML esterno e servizi host con ambito di gioco. La compatibilità usa adapter e negoziazione invece di ripristinare accesso host illimitato.

## Punti fermi del contratto v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Riferimenti tecnici canonici

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Pagine principali correlate

- [Guida sviluppatore](IT-Developer-Guide)
- [Pacchetti e SDK](IT-Package-SDK)
- [Fiducia e sicurezza](IT-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
