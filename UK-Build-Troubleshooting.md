# Збірка й усунення проблем — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Ця сторінка докладно описує Build & Troubleshooting у LeoMiniGames v0.7.0. Вона поєднує практичні кроки для користувачів, розробників, видавців і супроводжувачів із точними правилами runtime та пакетів.

**Ця мова підтримується застосунком v0.7.0.**

Головне правило v0.7.0 — не ламати підтримуваний legacy-контент і переводити новий контент на scoped host services, узгодження capabilities та явну валідацію.

Перед завершенням зміни потрібно перевірити runtime-поведінку, ресурси, локалізацію, збереження, lifecycle, введення, аудіо та відповідний шлях пакування desktop/mobile.

## Обсяг і призначення

> **Українська · v0.7.0 core documentation**

Build/release документація відділяє CI-покриття від реальної перевірки пристроїв. Signing, notarization, lifecycle, audio, touch та safe-area вимагають окремого QA.

## Опорні контракти v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Канонічні технічні посилання

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Пов’язані основні сторінки

- [Початок роботи](UK-Getting-Started)
- [Довіра та безпека](UK-Trust-Security)
- [v0.7.0](UK-Version-0.7.0)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локалізований підсумок контракту

У v0.7.0 підтримувані RCC-пакети v0.5/v0.6 залишаються чинними навіть без `api_version`; сучасні пакети узгоджують `api_version` і `required_capabilities`. Нові RCC використовують внутрішній префікс `/` і монтуються під `qrc:/mods/<id>/`; історичний layout `/mods/<id>` приймається лише коли namespace повністю ізольований усередині пакета. Зовнішній QML працює в окремому `QQmlEngine` з facade, обмеженими грою; це зменшує привілеї, але не є sandbox процесу. Постійний стан належить `GameSave`, налаштування — `GameSettings`, а довіра Official/Verified/Native-L3 надходить з авторитетних метаданих YoungLion, не з `manifest.json`. Audio і haptics є опціональними та мають безпечно деградувати.

## Очікування щодо релізу та QA

Перед публікацією перевірте QML і ресурси, `save → disk → reload → restore`, background/foreground і негайне закриття після важливої операції, зміну мови/теми в runtime, відповідність placeholders, desktop mouse/keyboard і mobile touch/safe-area, fallback audio/haptics, namespace RCC та trust metadata. CI, статичні валідатори, симулятори й cross-build є доказами, але не замінюють QA на реальному пристрої.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практичний робочий процес

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Точний контракт v0.7.0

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


## Сумісність і помилки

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

## Контрольний список релізу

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

> Назви API, ключі manifest, формати файлів і семантика trust канонічно визначені вихідним кодом репозиторію. У разі конфлікту діє контракт вихідного коду.

## Пов’язані сторінки

[Home](UK-Home) · [Getting Started](UK-Getting-Started) · [User Guide](UK-User-Guide) · [Architecture](UK-Architecture) · [Content System](UK-Content-System) · [Developer Guide](UK-Developer-Guide) · [Package & SDK](UK-Package-SDK) · [Host Services](UK-Host-Services) · [Plugin Levels](UK-Plugin-Levels) · [Theme & Localization](UK-Theme-Localization) · [Localization](UK-Localization) · [Save & Lifecycle](UK-Save-Lifecycle) · [Save System](UK-Save-System) · [Publisher Trust & Security](UK-Trust-Security) · [Security Model](UK-Security-Model) · [Build & Troubleshooting](UK-Build-Troubleshooting) · [Testing & QA](UK-Testing-QA) · [Licensing & Publishing](UK-Licensing-Publishing) · [FAQ](UK-FAQ) · [Version 0.7.0](UK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
