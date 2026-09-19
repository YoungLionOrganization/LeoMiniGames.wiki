# Saxlama və həyat dövrü — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

Oyun progress-i QSettings-də deyil, GameSave vasitəsilə saxlanılır. v0.7 bounded, SHA-256 yoxlamalı CBOR save, atomic write, backup recovery, ardıcıl migration və background/close/quit davamlılıq sərhədlərindən istifadə edir.

## v0.7.0 müqavilə dayaqları

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Kanonik texniki istinadlar

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Əlaqəli əsas səhifələr

- [Tərtibatçı bələdçisi](AZ-Developer-Guide)
- [Etibar və təhlükəsizlik](AZ-Trust-Security)
- [FAQ](AZ-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
