# Architektura — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Architektura v0.7.0 rozdziela shell, Game Host, zewnętrzny runtime QML i usługi hosta ograniczone do gry. Zgodność wsteczna używa adapterów i negocjacji pakietu zamiast nieograniczonego dostępu do hosta.

## Kotwice kontraktu v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Kanoniczne referencje techniczne

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Powiązane strony główne

- [Przewodnik dewelopera](PL-Developer-Guide)
- [Pakiety i SDK](PL-Package-SDK)
- [Zaufanie i bezpieczeństwo](PL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
