# ذخیره و چرخه‌عمر — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

وضعیت بازی با GameSave ذخیره می‌شود نه QSettings. v0.7 از CBOR محدود، SHA-256، atomic write، backup، migration مرتب و forced save در مرزهای lifecycle استفاده می‌کند.

## نقاط ثابت قرارداد v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## مرجع فنی کانونی

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## صفحه‌های اصلی مرتبط

- [راهنمای توسعه‌دهنده](FA-Developer-Guide)
- [اعتماد و امنیت](FA-Trust-Security)
- [پرسش‌های متداول](FA-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
