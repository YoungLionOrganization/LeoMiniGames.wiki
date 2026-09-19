# Developer Guide — Slovenčina — LeoMiniGames v0.7.0

> **Slovenčina · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Táto stránka podrobne dokumentuje Developer Guide pre LeoMiniGames v0.7.0 a spája praktické kroky s presnými pravidlami runtime a balíkov.

**Dokumentácia je v tomto jazyku úplná, ale jazyková podpora aplikácie je plánovaná a pre v0.7.0 sa neuvádza ako podporovaná.**

Hlavným princípom je zachovať podporovaný legacy obsah a pri novom obsahu používať scoped host services, capability negotiation a explicitnú validáciu.

Pred dokončením zmeny overte runtime správanie, zdroje, lokalizáciu, persistence, lifecycle, input, audio a príslušné desktop/mobile balenie.

## Rozsah a účel

Authoring maintainable games/mods for v0.7.0 with Qt Quick, host services, compatibility discipline and cross-platform behavior.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktický pracovný postup

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Presný kontrakt v0.7.0

Authoring maintainable games/mods for v0.7.0 with Qt Quick, host services, compatibility discipline and cross-platform behavior.

- Use QtQuick/QtQuick.Controls; do not import the private LeoMiniGames QML module.
- Use GameSave for progress, GameSettings for preferences, GameStats/Achievements for counters and unlocks.
- Use Viewport and GameInput instead of assuming fixed geometry or keyboard layout.
- Use GameI18n and GameTheme rather than hardcoded user-visible strings and presentation values.
- Treat audio/haptics as capabilities that may be unavailable.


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


```qml
// Preferences only
GameSettings.setValue("difficulty", "hard")

// Gameplay state
GameSave.set("coins", coins)
GameSave.autosave()

// Localized text
text: GameI18n.text("shop.buy", "Buy")

// Semantic presentation
color: GameTheme.color("alias.text.primary")
```


## Kompatibilita a chybové stavy

- Do not store coins/levels/inventory in QSettings.
- Do not assume Component.onCompleted has final viewport dimensions.
- Do not rely on arbitrary filesystem access from external QML.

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> Názvy API, manifest keys, formáty súborov a trust semantics sú kanonické v repository source. Pri konflikte platí source contract.

## Súvisiace stránky

[Home](SK-Home) · [Getting Started](SK-Getting-Started) · [User Guide](SK-User-Guide) · [Architecture](SK-Architecture) · [Content System](SK-Content-System) · [Developer Guide](SK-Developer-Guide) · [Package & SDK](SK-Package-SDK) · [Host Services](SK-Host-Services) · [Plugin Levels](SK-Plugin-Levels) · [Theme & Localization](SK-Theme-Localization) · [Localization](SK-Localization) · [Save & Lifecycle](SK-Save-Lifecycle) · [Save System](SK-Save-System) · [Publisher Trust & Security](SK-Trust-Security) · [Security Model](SK-Security-Model) · [Build & Troubleshooting](SK-Build-Troubleshooting) · [Testing & QA](SK-Testing-QA) · [Licensing & Publishing](SK-Licensing-Publishing) · [FAQ](SK-FAQ) · [Version 0.7.0](SK-Version-0.7.0)
