# Сборка и устранение неполадок — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Эта страница подробно описывает Build & Troubleshooting в LeoMiniGames v0.7.0. Здесь практические шаги для пользователей, разработчиков, издателей и сопровождающих объединены с точными правилами runtime и пакетов.

**Этот язык поддерживается приложением v0.7.0.**

Главное правило v0.7.0 — не ломать поддерживаемый legacy-контент и переводить новый контент на scoped host services, согласование capabilities и явную валидацию.

До завершения изменения необходимо проверить runtime-поведение, ресурсы, локализацию, сохранение, lifecycle, ввод, аудио и соответствующий путь упаковки desktop/mobile.

## Область и назначение

> **Русский · v0.7.0 core documentation**

Документация сборки и релиза отделяет покрытие CI от реальной проверки устройств. Подпись, notarization, lifecycle, audio, touch и safe-area требуют отдельного QA.

## Опорные контракты v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Канонические технические ссылки

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Связанные основные страницы

- [Начало работы](RU-Getting-Started)
- [Доверие и безопасность](RU-Trust-Security)
- [v0.7.0](RU-Version-0.7.0)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локализованная сводка контракта

В v0.7.0 поддерживаемые RCC-пакеты v0.5/v0.6 остаются допустимыми даже без `api_version`; современные пакеты согласуют `api_version` и `required_capabilities`. Новые RCC используют внутренний префикс `/` и монтируются в `qrc:/mods/<id>/`; историческая схема `/mods/<id>` принимается только при полном ограничении namespace пакетом. Внешний QML работает в отдельном `QQmlEngine` с facade, ограниченными конкретной игрой; это уменьшает привилегии, но не является процессной песочницей. Постоянное состояние хранится через `GameSave`, настройки — через `GameSettings`, а доверие Official/Verified/Native-L3 поступает из авторитетных метаданных YoungLion, а не из `manifest.json`. Аудио и haptics являются необязательными возможностями и должны безопасно отключаться при ошибке.

## Требования к выпуску и QA

Перед публикацией необходимо проверить QML и ресурсы, цепочку `save → disk → reload → restore`, background/foreground и немедленное закрытие после важной операции, переключение языка/темы во время работы, соответствие placeholders, мышь/клавиатуру desktop и touch/safe-area mobile, fallback аудио/haptics, namespace RCC и trust metadata. CI, статические валидаторы, симуляторы и cross-build дают доказательства, но не заменяют QA на реальном устройстве.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практический рабочий процесс

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Точный контракт v0.7.0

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


## Совместимость и ошибки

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

## Контрольный список релиза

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

> Имена API, ключи manifest, форматы файлов и семантика trust канонически определены исходным кодом репозитория. При конфликте действует контракт исходного кода.

## Связанные страницы

[Home](RU-Home) · [Getting Started](RU-Getting-Started) · [User Guide](RU-User-Guide) · [Architecture](RU-Architecture) · [Content System](RU-Content-System) · [Developer Guide](RU-Developer-Guide) · [Package & SDK](RU-Package-SDK) · [Host Services](RU-Host-Services) · [Plugin Levels](RU-Plugin-Levels) · [Theme & Localization](RU-Theme-Localization) · [Localization](RU-Localization) · [Save & Lifecycle](RU-Save-Lifecycle) · [Save System](RU-Save-System) · [Publisher Trust & Security](RU-Trust-Security) · [Security Model](RU-Security-Model) · [Build & Troubleshooting](RU-Build-Troubleshooting) · [Testing & QA](RU-Testing-QA) · [Licensing & Publishing](RU-Licensing-Publishing) · [FAQ](RU-FAQ) · [Version 0.7.0](RU-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
