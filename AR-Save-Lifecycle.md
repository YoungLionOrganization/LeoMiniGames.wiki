# الحفظ ودورة الحياة — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

تُحفظ حالة اللعبة عبر GameSave وليس QSettings. يستخدم v0.7 CBOR محدوداً مع SHA-256 وatomic write وbackup وmigration مرتبة وحفظاً إجبارياً عند حدود lifecycle.

## مرتكزات عقد v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## المراجع التقنية المعتمدة

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## الصفحات الأساسية المرتبطة

- [دليل المطور](AR-Developer-Guide)
- [الثقة والأمان](AR-Trust-Security)
- [الأسئلة الشائعة](AR-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
