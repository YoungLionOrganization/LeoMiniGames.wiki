# Збереження та життєвий цикл — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

Стан гри зберігається через GameSave, не QSettings. v0.7 використовує обмежені CBOR saves з SHA-256, атомарний запис, backup, послідовні migration і примусові saves на lifecycle-межах.

## Опорні контракти v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Канонічні технічні посилання

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Пов’язані основні сторінки

- [Посібник розробника](UK-Developer-Guide)
- [Довіра та безпека](UK-Trust-Security)
- [FAQ](UK-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
