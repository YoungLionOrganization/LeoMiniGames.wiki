# Αρχιτεκτονική — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Η αρχιτεκτονική v0.7.0 διαχωρίζει shell, Game Host, εξωτερικό QML runtime και game-scoped host services. Η συμβατότητα διατηρείται με adapters και package negotiation αντί για απεριόριστη πρόσβαση host.

## Σταθερά σημεία v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Κανονικές τεχνικές αναφορές

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Σχετικές βασικές σελίδες

- [Οδηγός προγραμματιστή](EL-Developer-Guide)
- [Πακέτα και SDK](EL-Package-SDK)
- [Εμπιστοσύνη και ασφάλεια](EL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
