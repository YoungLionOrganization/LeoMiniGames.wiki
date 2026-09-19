# Save & Lifecycle — Slovenčina — LeoMiniGames v0.7.0

> **Slovenčina · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Táto stránka podrobne dokumentuje Save & Lifecycle pre LeoMiniGames v0.7.0 a spája praktické kroky s presnými pravidlami runtime a balíkov.

**Dokumentácia je v tomto jazyku úplná, ale jazyková podpora aplikácie je plánovaná a pre v0.7.0 sa neuvádza ako podporovaná.**

Hlavným princípom je zachovať podporovaný legacy obsah a pri novom obsahu používať scoped host services, capability negotiation a explicitnú validáciu.

Pred dokončením zmeny overte runtime správanie, zdroje, lokalizáciu, persistence, lifecycle, input, audio a príslušné desktop/mobile balenie.

## Rozsah a účel

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktický pracovný postup

1. List every persistent field.
2. Write through GameSave and test disk reload.
3. Register migrations before loading older save versions.
4. Force save after important transactions and lifecycle boundaries.
5. For offline progress, compute with local variables then apply the result to UI once.

## Presný kontrakt v0.7.0

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

- Settings and gameplay state are intentionally separate domains.
- GameSave uses atomic primary writes and backup recovery.
- Background/close/quit are durability boundaries and use forced-save paths.
- Schema migrations must be explicit and ordered.
- Offline progression should calculate elapsed real time in batches rather than thousands of QML property updates.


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




## Kompatibilita a chybové stavy

- A recent autosave optimization must not skip a just-completed transaction.
- Do not store nested mutable progress only in QSettings.
- Do not silently relabel an old save when a required migration is missing.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Kontrolný zoznam vydania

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
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Názvy API, manifest keys, formáty súborov a trust semantics sú kanonické v repository source. Pri konflikte platí source contract.

## Súvisiace stránky

[Home](SK-Home) · [Getting Started](SK-Getting-Started) · [User Guide](SK-User-Guide) · [Architecture](SK-Architecture) · [Content System](SK-Content-System) · [Developer Guide](SK-Developer-Guide) · [Package & SDK](SK-Package-SDK) · [Host Services](SK-Host-Services) · [Plugin Levels](SK-Plugin-Levels) · [Theme & Localization](SK-Theme-Localization) · [Localization](SK-Localization) · [Save & Lifecycle](SK-Save-Lifecycle) · [Save System](SK-Save-System) · [Publisher Trust & Security](SK-Trust-Security) · [Security Model](SK-Security-Model) · [Build & Troubleshooting](SK-Build-Troubleshooting) · [Testing & QA](SK-Testing-QA) · [Licensing & Publishing](SK-Licensing-Publishing) · [FAQ](SK-FAQ) · [Version 0.7.0](SK-Version-0.7.0)
