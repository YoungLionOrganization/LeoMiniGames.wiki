# Developer Guide — Қазақша — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Бұл бет LeoMiniGames v0.7.0 үшін Developer Guide тақырыбын егжей-тегжейлі құжаттайды және практикалық қадамдарды нақты runtime және package ережелерімен біріктіреді.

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

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Нақты v0.7.0 келісімі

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


## Үйлесімділік және қате жағдайлары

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> API атаулары, manifest keys, file formats және trust semantics repository source ішінде канондық болып табылады. Қайшылықта source contract басым.

## Қатысты беттер

[Home](KK-Home) · [Getting Started](KK-Getting-Started) · [User Guide](KK-User-Guide) · [Architecture](KK-Architecture) · [Content System](KK-Content-System) · [Developer Guide](KK-Developer-Guide) · [Package & SDK](KK-Package-SDK) · [Host Services](KK-Host-Services) · [Plugin Levels](KK-Plugin-Levels) · [Theme & Localization](KK-Theme-Localization) · [Localization](KK-Localization) · [Save & Lifecycle](KK-Save-Lifecycle) · [Save System](KK-Save-System) · [Publisher Trust & Security](KK-Trust-Security) · [Security Model](KK-Security-Model) · [Build & Troubleshooting](KK-Build-Troubleshooting) · [Testing & QA](KK-Testing-QA) · [Licensing & Publishing](KK-Licensing-Publishing) · [FAQ](KK-FAQ) · [Version 0.7.0](KK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
