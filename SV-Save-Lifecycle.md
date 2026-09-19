# Sparning och livscykel — LeoMiniGames v0.7.0

> **Svenska · v0.7.0 core documentation**

Spelstatus lagras med GameSave, inte QSettings. v0.7 använder begränsade CBOR-saves med SHA-256, atomisk skrivning, backup, ordnade migrationer och tvingade saves vid lifecycle-gränser.

## v0.7.0-kontraktsankare

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Kanoniska tekniska referenser

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Relaterade kärnsidor

- [Utvecklarguide](SV-Developer-Guide)
- [Förtroende och säkerhet](SV-Trust-Security)
- [FAQ](SV-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
