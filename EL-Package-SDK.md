# Πακέτα και SDK — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Τα downloadable games/mods διατηρούν rcc-v1. Τα modern packages χρησιμοποιούν canonical resource prefix και προαιρετικά v0.7 metadata· το manifest δεν μπορεί να δώσει μόνο του Verified, Official ή Native/L3.

## Σταθερά σημεία v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Κανονικές τεχνικές αναφορές

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Σχετικές βασικές σελίδες

- [Οδηγός προγραμματιστή](EL-Developer-Guide)
- [Αρχιτεκτονική](EL-Architecture)
- [Εμπιστοσύνη και ασφάλεια](EL-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
