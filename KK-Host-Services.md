# Host Services — Қазақша — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Бұл бет LeoMiniGames v0.7.0 үшін Host Services тақырыбын егжей-тегжейлі құжаттайды және практикалық қадамдарды нақты runtime және package ережелерімен біріктіреді.

**Құжаттама бұл тілде толық, бірақ қолданбадағы тіл қолдауы жоспарланған және v0.7.0 үшін қолдау көрсетіледі деп жарияланбайды.**

Негізгі қағида — қолдау көрсетілетін legacy мазмұнын сақтау және жаңа мазмұнда scoped host services, capability negotiation және айқын validation қолдану.

Өзгерісті аяқталған деп санаудан бұрын runtime мінез-құлқын, ресурстарды, localization, persistence, lifecycle, input, audio және тиісті desktop/mobile packaging жолын тексеріңіз.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локализацияланған келісім түйіні

v0.7.0 нұсқасында қолдау көрсетілетін v0.5/v0.6 RCC пакеттері `api_version` болмаса да жарамды; заманауи пакеттер `api_version` және `required_capabilities` арқылы келіседі. Жаңа RCC ішкі `/` префиксін пайдаланады және host оларды `qrc:/mods/<id>/` астына mount етеді; тарихи `/mods/<id>` құрылымы namespace толық пакет ішінде шектелгенде ғана қабылданады. Сыртқы QML бөлек `QQmlEngine` ішінде game-scoped facade арқылы жұмыс істейді; бұл артықшылықтарды азайтады, бірақ process sandbox емес. Тұрақты ойын күйі `GameSave`, параметрлер `GameSettings` арқылы сақталады. Official/Verified/Native-L3 trust `manifest.json` арқылы берілмейді, ол беделді YoungLion metadata-дан келеді. Audio және haptics optional capability болып, қате кезінде қауіпсіз өшуі тиіс.

## Release және QA талаптары

Жариялау алдында QML/resources, `save → disk → reload → restore`, background/foreground және маңызды әрекеттен кейін бірден жабылу, runtime тіл/тақырып ауысуы, placeholder parity, desktop mouse/keyboard және mobile touch/safe-area, audio/haptics fallback, RCC namespace және trust metadata тексерілуі керек. CI, static validator, simulator және cross-build дәлел береді, бірақ нақты құрылғыдағы QA-ны алмастырмайды.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практикалық жұмыс ағыны

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Нақты v0.7.0 келісімі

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


## Үйлесімділік және қате жағдайлары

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

## Шығарылым тексеру тізімі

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

> API атаулары, manifest keys, file formats және trust semantics repository source ішінде канондық болып табылады. Қайшылықта source contract басым.

## Қатысты беттер

[Home](KK-Home) · [Getting Started](KK-Getting-Started) · [User Guide](KK-User-Guide) · [Architecture](KK-Architecture) · [Content System](KK-Content-System) · [Developer Guide](KK-Developer-Guide) · [Package & SDK](KK-Package-SDK) · [Host Services](KK-Host-Services) · [Plugin Levels](KK-Plugin-Levels) · [Theme & Localization](KK-Theme-Localization) · [Localization](KK-Localization) · [Save & Lifecycle](KK-Save-Lifecycle) · [Save System](KK-Save-System) · [Publisher Trust & Security](KK-Trust-Security) · [Security Model](KK-Security-Model) · [Build & Troubleshooting](KK-Build-Troubleshooting) · [Testing & QA](KK-Testing-QA) · [Licensing & Publishing](KK-Licensing-Publishing) · [FAQ](KK-FAQ) · [Version 0.7.0](KK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
