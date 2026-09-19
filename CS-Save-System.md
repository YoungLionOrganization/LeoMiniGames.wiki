# Save System — Čeština — LeoMiniGames v0.7.0

> **Čeština · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Tato stránka podrobně dokumentuje Save System pro LeoMiniGames v0.7.0 a spojuje praktické kroky s přesnými pravidly runtime a balíčků.

**Dokumentace je v tomto jazyce úplná, ale jazyková podpora aplikace je plánovaná a pro v0.7.0 se netvrdí.**

Hlavním pravidlem je zachovat podporovaný legacy obsah a nový obsah směřovat ke scoped host services, capability negotiation a explicitní validaci.

Před dokončením změny ověřte runtime chování, zdroje, lokalizaci, persistence, lifecycle, input, audio a příslušné desktop/mobile balení.

## Rozsah a účel

The .lmgsave binary contract, CBOR payload, SHA-256 integrity, QSaveFile atomic commit, backup behavior and schema migration chain.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktický pracovní postup

1. Set game state in the GameSave working map.
2. Call save(slot) or autosave at appropriate boundaries.
3. On load, validate magic/namespace/header/hash before exposing state.
4. Run ordered migrations when save schema is older.
5. After restore/migration, compare restored gameplay state with the original expected state.

## Přesný kontrakt v0.7.0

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


## Kompatibilita a chybové stavy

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

## Kontrolní seznam vydání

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

> Názvy API, manifest keys, formáty souborů a trust semantics jsou kanonicky definovány ve source repository. Při konfliktu platí source contract.

## Související stránky

[Home](CS-Home) · [Getting Started](CS-Getting-Started) · [User Guide](CS-User-Guide) · [Architecture](CS-Architecture) · [Content System](CS-Content-System) · [Developer Guide](CS-Developer-Guide) · [Package & SDK](CS-Package-SDK) · [Host Services](CS-Host-Services) · [Plugin Levels](CS-Plugin-Levels) · [Theme & Localization](CS-Theme-Localization) · [Localization](CS-Localization) · [Save & Lifecycle](CS-Save-Lifecycle) · [Save System](CS-Save-System) · [Publisher Trust & Security](CS-Trust-Security) · [Security Model](CS-Security-Model) · [Build & Troubleshooting](CS-Build-Troubleshooting) · [Testing & QA](CS-Testing-QA) · [Licensing & Publishing](CS-Licensing-Publishing) · [FAQ](CS-FAQ) · [Version 0.7.0](CS-Version-0.7.0)
