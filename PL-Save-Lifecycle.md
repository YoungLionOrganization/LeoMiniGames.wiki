# Zapisy i cykl życia — LeoMiniGames v0.7.0

> **Polski · v0.7.0 core documentation**

Stan gry zapisuje GameSave, nie QSettings. v0.7 używa ograniczonych zapisów CBOR z SHA-256, atomowego zapisu, backupu, uporządkowanych migracji i wymuszonych zapisów na granicach lifecycle.

## Kotwice kontraktu v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Kanoniczne referencje techniczne

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Powiązane strony główne

- [Przewodnik dewelopera](PL-Developer-Guide)
- [Zaufanie i bezpieczeństwo](PL-Trust-Security)
- [FAQ](PL-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
