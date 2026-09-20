# Host Services — Norsk bokmål — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Denne siden dokumenterer Host Services for LeoMiniGames v0.7.0 i detalj og kombinerer praktiske trinn med nøyaktige runtime- og pakkeregler.

**Dokumentasjonen er komplett på dette språket, men språkstøtte i applikasjonen er planlagt og hevdes ikke for v0.7.0.**

Hovedregelen er å bevare støttet legacy-innhold samtidig som nytt innhold bruker scoped host services, capability negotiation og eksplisitt validering.

Før en endring regnes som ferdig, må runtime-adferd, ressurser, lokalisering, persistence, lifecycle, input, audio og relevant desktop/mobile-pakking valideres.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalisert kontraktsammendrag

I v0.7.0 forblir støttede v0.5/v0.6 RCC-pakker gyldige uten `api_version`; moderne pakker forhandler `api_version` og `required_capabilities`. Nye RCC-pakker bruker internt prefiks `/` og monteres under `qrc:/mods/<id>/`; det historiske oppsettet `/mods/<id>` godtas bare når namespace er helt avgrenset i pakken. Ekstern QML kjører i en separat `QQmlEngine` med game-scoped facades; dette reduserer privilegier, men er ikke en process sandbox. Varig spilltilstand hører til `GameSave`, innstillinger til `GameSettings`, og Official/Verified/Native-L3 trust kommer fra autoritative YoungLion metadata, ikke `manifest.json`. Audio og haptics er valgfrie capabilities og må kunne feile trygt.

## Krav til release og QA

Før publisering må QML/resources, `save → disk → reload → restore`, background/foreground og umiddelbar lukking etter viktige handlinger, runtime språk-/temabytte, placeholder parity, desktop mouse/keyboard og mobile touch/safe-area, audio/haptics fallback, RCC namespace og trust metadata verifiseres. CI, statiske validatorer, simulatorer og cross-build er bevis, men erstatter ikke QA på ekte enheter.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktisk arbeidsflyt

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Nøyaktig v0.7.0-kontrakt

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


## Kompatibilitet og feiltilfeller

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

## Sjekkliste for utgivelse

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

> API-navn, manifest keys, filformater og trust semantics er kanoniske i repository source. Ved konflikt gjelder source contract.

## Relaterte sider

[Home](NB-Home) · [Getting Started](NB-Getting-Started) · [User Guide](NB-User-Guide) · [Architecture](NB-Architecture) · [Content System](NB-Content-System) · [Developer Guide](NB-Developer-Guide) · [Package & SDK](NB-Package-SDK) · [Host Services](NB-Host-Services) · [Plugin Levels](NB-Plugin-Levels) · [Theme & Localization](NB-Theme-Localization) · [Localization](NB-Localization) · [Save & Lifecycle](NB-Save-Lifecycle) · [Save System](NB-Save-System) · [Publisher Trust & Security](NB-Trust-Security) · [Security Model](NB-Security-Model) · [Build & Troubleshooting](NB-Build-Troubleshooting) · [Testing & QA](NB-Testing-QA) · [Licensing & Publishing](NB-Licensing-Publishing) · [FAQ](NB-FAQ) · [Version 0.7.0](NB-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
