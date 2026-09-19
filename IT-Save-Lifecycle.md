# Salvataggio e ciclo di vita — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

Lo stato di gioco usa GameSave, non QSettings. v0.7 usa salvataggi CBOR limitati e verificati SHA-256, scritture atomiche, backup, migrazioni ordinate e salvataggi forzati ai limiti lifecycle.

## Punti fermi del contratto v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Riferimenti tecnici canonici

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Pagine principali correlate

- [Guida sviluppatore](IT-Developer-Guide)
- [Fiducia e sicurezza](IT-Trust-Security)
- [FAQ](IT-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
