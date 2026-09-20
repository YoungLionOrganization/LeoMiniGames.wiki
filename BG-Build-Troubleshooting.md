# Build & Troubleshooting — Български — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Тази страница описва подробно Build & Troubleshooting за LeoMiniGames v0.7.0 и съчетава практически стъпки с точните правила за runtime и пакети.

**Документацията е пълна на този език, но езиковата поддръжка в приложението е планирана и не се заявява за v0.7.0.**

Основният принцип е да се запази поддържаното legacy съдържание, а новото съдържание да използва scoped host services, capability negotiation и ясна валидация.

Преди промяната да се счита за завършена, проверете runtime поведението, ресурсите, локализацията, persistence, lifecycle, input, audio и съответното desktop/mobile пакетиране.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локализирано резюме на договора

В v0.7.0 поддържаните v0.5/v0.6 RCC пакети остават валидни дори без `api_version`; модерните пакети договарят `api_version` и `required_capabilities`. Новите RCC използват вътрешен префикс `/` и се монтират под `qrc:/mods/<id>/`; историческият layout `/mods/<id>` се приема само когато namespace е изцяло ограничен в пакета. Външният QML работи в отделен `QQmlEngine` с game-scoped facades; това намалява привилегиите, но не е process sandbox. Постоянното състояние използва `GameSave`, предпочитанията `GameSettings`, а доверие Official/Verified/Native-L3 идва от авторитетни YoungLion metadata, не от `manifest.json`. Audio и haptics са незадължителни capabilities и трябва да отказват безопасно.

## Изисквания за release и QA

Преди публикуване проверете QML/resources, `save → disk → reload → restore`, background/foreground и незабавно затваряне след важна операция, runtime смяна на език/тема, placeholder parity, desktop mouse/keyboard и mobile touch/safe-area, fallback за audio/haptics, RCC namespace и trust metadata. CI, статични validators, simulator и cross-build са доказателства, но не заменят QA на реално устройство.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практически работен процес

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Точен договор v0.7.0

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


## Съвместимост и грешки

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

## Контролен списък за издание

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

> API имената, manifest ключовете, файловите формати и trust семантиката са канонични в source кода на repository. При конфликт важи source contract.

## Свързани страници

[Home](BG-Home) · [Getting Started](BG-Getting-Started) · [User Guide](BG-User-Guide) · [Architecture](BG-Architecture) · [Content System](BG-Content-System) · [Developer Guide](BG-Developer-Guide) · [Package & SDK](BG-Package-SDK) · [Host Services](BG-Host-Services) · [Plugin Levels](BG-Plugin-Levels) · [Theme & Localization](BG-Theme-Localization) · [Localization](BG-Localization) · [Save & Lifecycle](BG-Save-Lifecycle) · [Save System](BG-Save-System) · [Publisher Trust & Security](BG-Trust-Security) · [Security Model](BG-Security-Model) · [Build & Troubleshooting](BG-Build-Troubleshooting) · [Testing & QA](BG-Testing-QA) · [Licensing & Publishing](BG-Licensing-Publishing) · [FAQ](BG-FAQ) · [Version 0.7.0](BG-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
