# Пакети та SDK — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Завантажувані ігри та моди зберігають rcc-v1. Сучасні пакети використовують канонічний resource prefix та необов’язкові v0.7 metadata; manifest не може сам надати Verified, Official або Native/L3.

## Опорні контракти v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Канонічні технічні посилання

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Пов’язані основні сторінки

- [Посібник розробника](UK-Developer-Guide)
- [Архітектура](UK-Architecture)
- [Довіра та безпека](UK-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
