# Host Services — Slovenčina — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Táto stránka podrobne dokumentuje Host Services pre LeoMiniGames v0.7.0 a spája praktické kroky s presnými pravidlami runtime a balíkov.

**Dokumentácia je v tomto jazyku úplná, ale jazyková podpora aplikácie je plánovaná a pre v0.7.0 sa neuvádza ako podporovaná.**

Hlavným princípom je zachovať podporovaný legacy obsah a pri novom obsahu používať scoped host services, capability negotiation a explicitnú validáciu.

Pred dokončením zmeny overte runtime správanie, zdroje, lokalizáciu, persistence, lifecycle, input, audio a príslušné desktop/mobile balenie.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalizované zhrnutie kontraktu

Vo v0.7.0 zostávajú podporované balíky RCC v0.5/v0.6 platné aj bez `api_version`; moderné balíky vyjednávajú `api_version` a `required_capabilities`. Nové RCC používajú interný prefix `/` a host ich mountuje pod `qrc:/mods/<id>/`; historický layout `/mods/<id>` sa prijíma iba vtedy, keď je namespace úplne uzavretý v balíku. Externý QML beží v samostatnom `QQmlEngine` s game-scoped facades; znižuje to oprávnenia, ale nejde o process sandbox. Trvalý stav patrí do `GameSave`, preferencie do `GameSettings` a dôvera Official/Verified/Native-L3 pochádza z autoritatívnych YoungLion metadata, nie z `manifest.json`. Audio a haptics sú voliteľné capabilities a musia zlyhať bezpečne.

## Požiadavky na release a QA

Pred publikovaním overte QML/resources, `save → disk → reload → restore`, background/foreground a okamžité zatvorenie po dôležitej akcii, runtime zmenu jazyka/témy, placeholder parity, desktop mouse/keyboard a mobile touch/safe-area, fallback audio/haptics, RCC namespace a trust metadata. CI, statické validátory, simulátory a cross-buildy sú dôkazom, ale nenahrádzajú QA na reálnom zariadení.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktický pracovný postup

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Presný kontrakt v0.7.0

The game-facing service surface: theme, i18n, save, settings, audio, haptics, input, lifecycle, stats, achievements, resources, logging, events, random and clock.

- GameTheme exposes semantic presentation tokens.
- GameI18n resolves locale fallback and runtime language changes.
- GameSave provides game-state persistence; GameSettings is preference-only.
- GameAudio/Haptics fail safely when a backend/capability is unavailable.
- GameInput centralizes actions and physical keyboard handling.
- `Lifecycle` provides pause/resume/background/foreground/save/close boundaries.
- GameResources and GameLogger are package-scoped.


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
GameTheme      semantic theme tokens/surfaces
GameI18n       text + locale fallback
GameSave       durable gameplay state
GameSettings   per-game preferences
GameAudio      SFX/music groups
Haptics        optional tactile feedback
GameInput      actions and analog values
Lifecycle      pause/resume/background/save/close
GameStats      bounded counters/scores
Achievements   unlock/progress state
GameResources  package-scoped resource lookup
GameLogger     scoped diagnostics
GameRandom     deterministic PRNG
GameClock      lifecycle-friendly monotonic clock
GameEvents     local in-game event bus
```


## Kompatibilita a chybové stavy

- Legacy names are facades, not raw host objects.
- GameEvents is local to one game, not a cross-plugin message bus.
- GameRandom state must be saved when deterministic continuation matters.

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

- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)
- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Názvy API, manifest keys, formáty súborov a trust semantics sú kanonické v repository source. Pri konflikte platí source contract.

## Súvisiace stránky

[Home](SK-Home) · [Getting Started](SK-Getting-Started) · [User Guide](SK-User-Guide) · [Architecture](SK-Architecture) · [Content System](SK-Content-System) · [Developer Guide](SK-Developer-Guide) · [Package & SDK](SK-Package-SDK) · [Host Services](SK-Host-Services) · [Plugin Levels](SK-Plugin-Levels) · [Theme & Localization](SK-Theme-Localization) · [Localization](SK-Localization) · [Save & Lifecycle](SK-Save-Lifecycle) · [Save System](SK-Save-System) · [Publisher Trust & Security](SK-Trust-Security) · [Security Model](SK-Security-Model) · [Build & Troubleshooting](SK-Build-Troubleshooting) · [Testing & QA](SK-Testing-QA) · [Licensing & Publishing](SK-Licensing-Publishing) · [FAQ](SK-FAQ) · [Version 0.7.0](SK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
