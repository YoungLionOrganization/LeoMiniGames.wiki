# Sauvegarde et cycle de vie — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

L’état de jeu passe par GameSave et non QSettings. v0.7 utilise des sauvegardes CBOR bornées et vérifiées SHA-256, des écritures atomiques, sauvegardes de secours, migrations ordonnées et commits forcés aux limites lifecycle.

## Points contractuels v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Références techniques canoniques

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Pages principales associées

- [Guide développeur](FR-Developer-Guide)
- [Confiance et sécurité](FR-Trust-Security)
- [FAQ](FR-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
