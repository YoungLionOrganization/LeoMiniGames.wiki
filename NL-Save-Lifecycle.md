# Opslaan en lifecycle — LeoMiniGames v0.7.0

> **Nederlands · v0.7.0 core documentation**

Spelstatus gebruikt GameSave, niet QSettings. v0.7 gebruikt begrensde CBOR-saves met SHA-256, atomair schrijven, backup, geordende migraties en geforceerde saves bij lifecycle-grenzen.

## v0.7.0-contractankers

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Canonieke technische referenties

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Gerelateerde kernpagina’s

- [Ontwikkelaarshandleiding](NL-Developer-Guide)
- [Vertrouwen en beveiliging](NL-Trust-Security)
- [FAQ](NL-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
