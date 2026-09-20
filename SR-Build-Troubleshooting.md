# Build & Troubleshooting — Српски — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Ова страница детаљно документује Build & Troubleshooting за LeoMiniGames v0.7.0 и спаја практичне кораке са тачним runtime и package правилима.

**Документација је потпуна на овом језику, али је језичка подршка апликације планирана и не тврди се за v0.7.0.**

Главни принцип је очување подржаног legacy садржаја и употреба scoped host services, capability negotiation и јасне validation за нови садржај.

Пре него што се промена сматра завршеном, проверите runtime понашање, ресурсе, localization, persistence, lifecycle, input, audio и одговарајући desktop/mobile packaging.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локализовани сажетак уговора

У v0.7.0 подржани v0.5/v0.6 RCC пакети остају важећи и без `api_version`; модерни пакети преговарају `api_version` и `required_capabilities`. Нови RCC користи интерни prefix `/` и host га mount-ује под `qrc:/mods/<id>/`; историјски layout `/mods/<id>` прихвата се само када је namespace потпуно ограничен на пакет. Спољни QML ради у засебном `QQmlEngine` са game-scoped facade-ама; то смањује привилегије, али није process sandbox. Трајно стање игре припада `GameSave`, подешавања `GameSettings`, а Official/Verified/Native-L3 trust долази из ауторитативног YoungLion metadata, не из `manifest.json`. Audio и haptics су optional capabilities и морају безбедно да откажу.

## Захтеви за release и QA

Пре објављивања проверите QML/resources, `save → disk → reload → restore`, background/foreground и тренутно затварање после важне радње, runtime промену језика/теме, placeholder parity, desktop mouse/keyboard и mobile touch/safe-area, audio/haptics fallback, RCC namespace и trust metadata. CI, static validators, simulator и cross-build су докази, али не замењују QA на стварном уређају.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практичан радни ток

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Тачан v0.7.0 уговор

CMake/Qt requirements, desktop/mobile packaging, common runtime failures, Android signing and the distinction between CI build success and real-device QA.

- Source floor is Qt 6.5+ with C++20 and CMake; local Qt 6.11.1 is supported.
- CI may use Qt 6.10.2 for online package reliability without redefining the source floor.
- Release targets include desktop archives/installers, Android APK/AAB and test-oriented Apple artifacts.
- Android signing secrets belong in GitHub Actions secrets, never the repository.
- Static validators do not replace a real Qt build or device test.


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


```bash
python3 tools/source_guard.py
python3 tools/validate_project.py
python3 tools/sanity_check.py
python3 tools/security_audit.py
python3 tools/validate_i18n.py
python3 tools/validate_distribution.py
python3 tools/audit_prebuilt_binaries.py
python3 tools/validate_v070.py
```


## Компатибилност и грешке

- Do not call unsigned macOS/iOS artifacts notarized/App-Store-ready.
- Do not assume Android external RCC audio works because desktop does.
- Do not ignore QML runtime warnings after a successful compile.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Контролна листа издања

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

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

> API имена, manifest keys, file formats и trust semantics канонски су дефинисани у repository source. У случају сукоба важи source contract.

## Повезане странице

[Home](SR-Home) · [Getting Started](SR-Getting-Started) · [User Guide](SR-User-Guide) · [Architecture](SR-Architecture) · [Content System](SR-Content-System) · [Developer Guide](SR-Developer-Guide) · [Package & SDK](SR-Package-SDK) · [Host Services](SR-Host-Services) · [Plugin Levels](SR-Plugin-Levels) · [Theme & Localization](SR-Theme-Localization) · [Localization](SR-Localization) · [Save & Lifecycle](SR-Save-Lifecycle) · [Save System](SR-Save-System) · [Publisher Trust & Security](SR-Trust-Security) · [Security Model](SR-Security-Model) · [Build & Troubleshooting](SR-Build-Troubleshooting) · [Testing & QA](SR-Testing-QA) · [Licensing & Publishing](SR-Licensing-Publishing) · [FAQ](SR-FAQ) · [Version 0.7.0](SR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
