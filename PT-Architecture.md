# Arquitetura — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

A arquitetura v0.7.0 separa shell, Game Host, runtime QML externo e serviços do host com escopo por jogo. A compatibilidade é mantida por adaptadores e negociação, não por acesso irrestrito ao host.

## Âncoras do contrato v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Referências técnicas canônicas

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Páginas principais relacionadas

- [Guia do desenvolvedor](PT-Developer-Guide)
- [Pacotes e SDK](PT-Package-SDK)
- [Confiança e segurança](PT-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
