# Save & Lifecycle — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

Gameplay state is persisted through GameSave, not QSettings. v0.7 uses bounded, checksummed CBOR saves with atomic writes, backup recovery, ordered migrations and explicit durability boundaries for background/close/quit.

## v0.7.0 contract anchors

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Canonical technical references

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Related core pages

- [Developer Guide](EN-Developer-Guide)
- [Trust & Security](EN-Trust-Security)
- [FAQ](EN-FAQ)
