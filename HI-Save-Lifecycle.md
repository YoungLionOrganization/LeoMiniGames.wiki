# सेव और लाइफसाइकल — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

Game state GameSave से persist होता है, QSettings से नहीं। v0.7 bounded CBOR saves, SHA-256, atomic write, backup, ordered migration और lifecycle boundaries पर forced save उपयोग करता है।

## v0.7.0 अनुबंध आधार

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## कैनोनिकल तकनीकी संदर्भ

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## संबंधित मुख्य पेज

- [डेवलपर गाइड](HI-Developer-Guide)
- [विश्वास और सुरक्षा](HI-Trust-Security)
- [FAQ](HI-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
