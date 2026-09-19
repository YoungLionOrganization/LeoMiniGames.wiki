# Сохранения и жизненный цикл — LeoMiniGames v0.7.0

> **Русский · v0.7.0 core documentation**

Игровое состояние хранится через GameSave, а не QSettings. v0.7 использует ограниченные CBOR-сохранения с SHA-256, атомарную запись, backup, упорядоченные миграции и принудительное сохранение на lifecycle-границах.

## Опорные контракты v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Канонические технические ссылки

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Связанные основные страницы

- [Руководство разработчика](RU-Developer-Guide)
- [Доверие и безопасность](RU-Trust-Security)
- [FAQ](RU-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
