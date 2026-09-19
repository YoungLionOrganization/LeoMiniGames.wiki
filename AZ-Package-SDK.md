# Paket və SDK — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

Adi yüklənən oyun/mod paketləri rcc-v1 formatını saxlayır. Modern paketlər kanonik resource prefix və v0.7 metadata-dan istifadə edir; Verified, Official və Native/L3 səlahiyyəti manifest daxilindən öz-özünə verilə bilməz.

## v0.7.0 müqavilə dayaqları

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanonik texniki istinadlar

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Əlaqəli əsas səhifələr

- [Tərtibatçı bələdçisi](AZ-Developer-Guide)
- [Arxitektura](AZ-Architecture)
- [Etibar və təhlükəsizlik](AZ-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
