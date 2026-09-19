# Save System — עברית — LeoMiniGames v0.7.0

> **עברית · LeoMiniGames v0.7.0 · documentation complete / app language planned**

דף זה מתעד בפירוט את Save System עבור LeoMiniGames v0.7.0 ומשלב שלבים מעשיים עם כללי runtime וחבילות מדויקים.

**התיעוד מלא בשפה זו, אך תמיכת השפה ביישום מתוכננת ואינה נטענת כתמיכה ב-v0.7.0.**

העיקרון המרכזי הוא לשמור על תוכן legacy נתמך ולהעביר תוכן חדש ל-scoped host services, capability negotiation ואימות מפורש.

לפני שהשינוי נחשב שלם יש לבדוק התנהגות runtime, משאבים, localization, persistence, lifecycle, input, audio ואריזת desktop/mobile המתאימה.

## היקף ומטרה

The .lmgsave binary contract, CBOR payload, SHA-256 integrity, QSaveFile atomic commit, backup behavior and schema migration chain.

<!-- LMG-WIKI-EXPANDED-V3 -->

## תהליך עבודה מעשי

1. Set game state in the GameSave working map.
2. Call save(slot) or autosave at appropriate boundaries.
3. On load, validate magic/namespace/header/hash before exposing state.
4. Run ordered migrations when save schema is older.
5. After restore/migration, compare restored gameplay state with the original expected state.

## חוזה v0.7.0 מדויק

The .lmgsave binary contract, CBOR payload, SHA-256 integrity, QSaveFile atomic commit, backup behavior and schema migration chain.

- Each game is sandboxed under saves/<gameId>/.
- Slot names are restricted tokens.
- .lmgsave contains magic, CBOR-header length, metadata header and a CBOR map payload.
- The header records format version, game ID/version, save schema, UTC timestamp and SHA-256.
- Before replacing a valid primary file, a backup is written; restoreBackup validates before copying.


### Runtime invariants

| Area | v0.7.0 invariant |
| --- | --- |
| Package compatibility | Supported v0.5/v0.6 RCC packages are not rejected merely for missing v0.7 metadata. |
| Modern package API | `api_version` / `required_capabilities` participate in negotiation; unknown hard requirements produce a readable incompatibility result. |
| RCC mount | Canonical internal prefix `/` is mounted below `qrc:/mods/<id>/`; legacy `/mods/<id>` is compatibility-only and namespace-contained. |
| External QML | Runs in a separate `QQmlEngine` with game-scoped service facades. This is privilege reduction, not a process sandbox. |
| Persistence | `GameSave` handles game state; `GameSettings` handles preferences; lifecycle background/close paths are durability boundaries. |
| Theme / i18n | Games should consume host theme/i18n services. Missing translations use deterministic fallback; theme changes should propagate through bindings. |
| Trust | `official`, `verified`, `native` or `plugin_level` values inside `manifest.json` cannot create authoritative trust. |
| Native/L3 | Separate reviewed path; not automatically allowed by license, manifest or source availability. |
| Optional hardware/backend | Audio/haptics capability failure must be non-fatal. |
| QA | Static validation and CI build success do not equal real-device verification. |


```text
.lmgsave
1. 8-byte LMGSAVE\0 magic
2. 32-bit big-endian CBOR-header length
3. CBOR header: format version, game ID/version, save schema, UTC timestamp, SHA-256
4. CBOR map payload
```


## תאימות ומקרי כשל

- Do not assume a successful set() call means data reached disk.
- Do not bypass the game namespace.
- Do not rewrite backup schema metadata during a raw restore.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## רשימת בדיקות לשחרור

- [ ] v0.7.0 version scope is stated.
- [ ] Package/runtime identity and entry point are valid.
- [ ] QRC/RCC resources exist at the paths referenced by QML/manifest.
- [ ] User-visible strings use the localization system and placeholders are preserved.
- [ ] Persistent fields have both write and restore paths.
- [ ] Lifecycle/background/close persistence was exercised.
- [ ] Theme aliases and runtime theme switching were checked.
- [ ] Audio/haptics capability failure is safe.
- [ ] Mouse/keyboard and touch/mobile controls were reviewed where applicable.
- [ ] Publisher/trust claims come from authoritative metadata, not local manifest text.
- [ ] Static validator results are not presented as physical-device verification.

## Canonical repository references

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)

> שמות API, מפתחות manifest, פורמטי קבצים ו-trust semantics מוגדרים באופן קנוני ב-source של repository. במקרה של סתירה, source contract גובר.

## דפים קשורים

[Home](HE-Home) · [Getting Started](HE-Getting-Started) · [User Guide](HE-User-Guide) · [Architecture](HE-Architecture) · [Content System](HE-Content-System) · [Developer Guide](HE-Developer-Guide) · [Package & SDK](HE-Package-SDK) · [Host Services](HE-Host-Services) · [Plugin Levels](HE-Plugin-Levels) · [Theme & Localization](HE-Theme-Localization) · [Localization](HE-Localization) · [Save & Lifecycle](HE-Save-Lifecycle) · [Save System](HE-Save-System) · [Publisher Trust & Security](HE-Trust-Security) · [Security Model](HE-Security-Model) · [Build & Troubleshooting](HE-Build-Troubleshooting) · [Testing & QA](HE-Testing-QA) · [Licensing & Publishing](HE-Licensing-Publishing) · [FAQ](HE-FAQ) · [Version 0.7.0](HE-Version-0.7.0)
