# Version 0.7.0 — Қазақша — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Бұл бет LeoMiniGames v0.7.0 үшін Version 0.7.0 тақырыбын егжей-тегжейлі құжаттайды және практикалық қадамдарды нақты runtime және package ережелерімен біріктіреді.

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

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Нақты v0.7.0 келісімі

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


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




## Үйлесімділік және қате жағдайлары

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API атаулары, manifest keys, file formats және trust semantics repository source ішінде канондық болып табылады. Қайшылықта source contract басым.

## Қатысты беттер

[Home](KK-Home) · [Getting Started](KK-Getting-Started) · [User Guide](KK-User-Guide) · [Architecture](KK-Architecture) · [Content System](KK-Content-System) · [Developer Guide](KK-Developer-Guide) · [Package & SDK](KK-Package-SDK) · [Host Services](KK-Host-Services) · [Plugin Levels](KK-Plugin-Levels) · [Theme & Localization](KK-Theme-Localization) · [Localization](KK-Localization) · [Save & Lifecycle](KK-Save-Lifecycle) · [Save System](KK-Save-System) · [Publisher Trust & Security](KK-Trust-Security) · [Security Model](KK-Security-Model) · [Build & Troubleshooting](KK-Build-Troubleshooting) · [Testing & QA](KK-Testing-QA) · [Licensing & Publishing](KK-Licensing-Publishing) · [FAQ](KK-FAQ) · [Version 0.7.0](KK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
