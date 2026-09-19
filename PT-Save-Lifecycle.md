# Salvamento e ciclo de vida — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

O estado do jogo usa GameSave, não QSettings. v0.7 usa saves CBOR limitados com SHA-256, escrita atômica, backup, migrações ordenadas e salvamento forçado em limites do lifecycle.

## Âncoras do contrato v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Referências técnicas canônicas

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Páginas principais relacionadas

- [Guia do desenvolvedor](PT-Developer-Guide)
- [Confiança e segurança](PT-Trust-Security)
- [FAQ](PT-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
