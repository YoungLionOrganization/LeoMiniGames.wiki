# Arxitektura — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

v0.7.0 arxitekturası shell, Game Host, xarici QML runtime və oyun-səviyyəli host servislərini ayırır. Geri uyğunluq məhdudiyyətsiz host çıxışını qaytarmaqla deyil, adapter və paket negotiation ilə təmin olunur.

## v0.7.0 müqavilə dayaqları

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Kanonik texniki istinadlar

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Əlaqəli əsas səhifələr

- [Tərtibatçı bələdçisi](AZ-Developer-Guide)
- [Paket və SDK](AZ-Package-SDK)
- [Etibar və təhlükəsizlik](AZ-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
