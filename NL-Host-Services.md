# Host Services — Nederlands — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Deze pagina documenteert Host Services voor LeoMiniGames v0.7.0 in detail. Praktische stappen voor gebruikers, ontwikkelaars, publishers en maintainers worden gecombineerd met de exacte runtime- en pakketregels.

**Deze taal wordt ondersteund door de v0.7.0-applicatie.**

De hoofdregel in v0.7.0 is ondersteunde legacy-inhoud behouden terwijl nieuwe inhoud scoped host services, capability negotiation en expliciete validatie gebruikt.

Voordat een wijziging klaar is, moeten runtimegedrag, resources, lokalisatie, persistentie, lifecycle, input, audio en het relevante desktop/mobile-pakketpad worden gevalideerd.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Gelokaliseerde contractsamenvatting

In v0.7.0 blijven ondersteunde v0.5/v0.6-RCC-pakketten geldig wanneer `api_version` ontbreekt; moderne pakketten onderhandelen over `api_version` en `required_capabilities`. Nieuwe RCC’s gebruiken intern prefix `/` en worden gemount onder `qrc:/mods/<id>/`; de historische indeling `/mods/<id>` wordt alleen geaccepteerd als de namespace volledig begrensd blijft. Externe QML draait in een aparte `QQmlEngine` met game-scoped facades; dit vermindert privileges maar is geen process-sandbox. Duurzame spelstatus hoort in `GameSave`, voorkeuren in `GameSettings`, en Official/Verified/Native-L3-trust komt uit autoritatieve YoungLion-metadata, niet uit `manifest.json`. Audio en haptics zijn optionele capabilities en moeten veilig kunnen uitvallen.

## Release- en QA-verwachtingen

Controleer vóór publicatie QML-parsing en resources, `save → disk → reload → restore`, background/foreground en direct sluiten na belangrijke acties, runtime taal/thema-wijzigingen, placeholder-pariteit, desktop muis/toetsenbord en mobiele touch/safe-area-paden, audio/haptics-fallback, RCC-namespace en trustmetadata. CI, statische validators, simulators en cross-builds leveren bewijs, maar vervangen geen QA op echte apparaten.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktische workflow

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Exact v0.7.0-contract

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


## Compatibiliteit en foutgevallen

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

## Releasechecklist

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

> API-namen, manifestsleutels, bestandsformaten en trust-semantiek zijn canoniek in de repositorybron. Bij conflict geldt het broncontract.

## Gerelateerde pagina’s

[Home](NL-Home) · [Getting Started](NL-Getting-Started) · [User Guide](NL-User-Guide) · [Architecture](NL-Architecture) · [Content System](NL-Content-System) · [Developer Guide](NL-Developer-Guide) · [Package & SDK](NL-Package-SDK) · [Host Services](NL-Host-Services) · [Plugin Levels](NL-Plugin-Levels) · [Theme & Localization](NL-Theme-Localization) · [Localization](NL-Localization) · [Save & Lifecycle](NL-Save-Lifecycle) · [Save System](NL-Save-System) · [Publisher Trust & Security](NL-Trust-Security) · [Security Model](NL-Security-Model) · [Build & Troubleshooting](NL-Build-Troubleshooting) · [Testing & QA](NL-Testing-QA) · [Licensing & Publishing](NL-Licensing-Publishing) · [FAQ](NL-FAQ) · [Version 0.7.0](NL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
