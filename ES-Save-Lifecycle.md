# Guardado y ciclo de vida — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

El progreso se guarda con GameSave, no con QSettings. v0.7 usa CBOR limitado, checksum SHA-256, escritura atómica, copia de seguridad, migraciones ordenadas y guardado forzado en límites del ciclo de vida.

## Puntos contractuales de v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Referencias técnicas canónicas

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Páginas principales relacionadas

- [Guía para desarrolladores](ES-Developer-Guide)
- [Confianza y seguridad](ES-Trust-Security)
- [Preguntas frecuentes](ES-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
