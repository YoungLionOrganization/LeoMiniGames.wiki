# Kayıt ve Yaşam Döngüsü — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Oyun ilerlemesi QSettings yerine GameSave ile saklanır. v0.7 bounded ve SHA-256 kontrollü CBOR save, atomic write, backup recovery, sıralı migration ve background/close/quit dayanıklılık sınırlarını kullanır.

## v0.7.0 sözleşme sabitleri

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Kanonik teknik referanslar

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## İlgili temel sayfalar

- [Geliştirici Rehberi](TR-Developer-Guide)
- [Güven ve Güvenlik](TR-Trust-Security)
- [SSS](TR-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
