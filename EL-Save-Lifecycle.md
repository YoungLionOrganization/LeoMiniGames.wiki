# Αποθήκευση και κύκλος ζωής — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Η κατάσταση παιχνιδιού αποθηκεύεται με GameSave, όχι QSettings. Το v0.7 χρησιμοποιεί bounded CBOR saves, SHA-256, atomic write, backup, ordered migrations και forced saves στα lifecycle boundaries.

## Σταθερά σημεία v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Κανονικές τεχνικές αναφορές

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Σχετικές βασικές σελίδες

- [Οδηγός προγραμματιστή](EL-Developer-Guide)
- [Εμπιστοσύνη και ασφάλεια](EL-Trust-Security)
- [FAQ](EL-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
