# Пакеты и SDK — LeoMiniGames v0.7.0

> **Русский · v0.7.0 core documentation**

Обычные скачиваемые игры и моды сохраняют формат rcc-v1. Современные пакеты используют канонический resource prefix и необязательные метаданные v0.7; manifest не может сам выдать себе Verified, Official или Native/L3.

## Опорные контракты v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Канонические технические ссылки

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Связанные основные страницы

- [Руководство разработчика](RU-Developer-Guide)
- [Архитектура](RU-Architecture)
- [Доверие и безопасность](RU-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
