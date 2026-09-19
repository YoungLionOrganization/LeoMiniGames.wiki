# Speichern & Lebenszyklus — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Spielzustand wird über GameSave und nicht über QSettings gespeichert. v0.7 verwendet begrenzte, per SHA-256 geprüfte CBOR-Saves, atomare Schreibvorgänge, Backups, Migrationen und erzwungene Saves an Lifecycle-Grenzen.

## v0.7.0-Vertragsanker

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Kanonische technische Referenzen

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Verwandte Kernseiten

- [Entwicklerhandbuch](DE-Developer-Guide)
- [Vertrauen & Sicherheit](DE-Trust-Security)
- [FAQ](DE-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
