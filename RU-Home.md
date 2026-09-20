# Главная — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Эта страница подробно описывает Home в LeoMiniGames v0.7.0. Здесь практические шаги для пользователей, разработчиков, издателей и сопровождающих объединены с точными правилами runtime и пакетов.

**Этот язык поддерживается приложением v0.7.0.**

Главное правило v0.7.0 — не ломать поддерживаемый legacy-контент и переводить новый контент на scoped host services, согласование capabilities и явную валидацию.

До завершения изменения необходимо проверить runtime-поведение, ресурсы, локализацию, сохранение, lifecycle, ввод, аудио и соответствующий путь упаковки desktop/mobile.

## Область и назначение

> **Русский · v0.7.0 core documentation**

LeoMiniGames — модульный лаунчер мини-игр, среда выполнения и экосистема контента на Qt 6 / Qt Quick. Этот раздел объединяет документацию v0.7.0 для пользователей, разработчиков и технической справки.

## Связанные основные страницы

- [Начало работы](RU-Getting-Started)
- [Руководство пользователя](RU-User-Guide)
- [Архитектура](RU-Architecture)
- [Руководство разработчика](RU-Developer-Guide)
- [Пакеты и SDK](RU-Package-SDK)
- [Темы и локализация](RU-Theme-Localization)
- [Сохранения и жизненный цикл](RU-Save-Lifecycle)
- [Доверие и безопасность](RU-Trust-Security)
- [Сборка и устранение неполадок](RU-Build-Troubleshooting)
- [FAQ](RU-FAQ)
- [v0.7.0](RU-Version-0.7.0)

## Статус перевода

Core-page coverage: **complete for the current v0.7.0 application locale set**. Deep API/ABI specifications remain canonical in English so exact contracts do not drift between translations. Native-speaker review is still welcome for wording improvements.

## Канонические технические ссылки

- [English canonical technical home](EN-Home)
- [Documentation map](Documentation-Map)

## Связанные основные страницы

- [Начало работы](RU-Getting-Started)
- [Руководство пользователя](RU-User-Guide)
- [Руководство разработчика](RU-Developer-Guide)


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

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Точный контракт v0.7.0

Navigation hub for the v0.7.0 documentation set, language status and the split between end-user, developer and canonical reference material.

- Use this language Home as the starting point for localized documentation.
- Runtime-supported and documentation-only languages are distinguished explicitly.
- The English canonical reference remains the source for exact API, ABI, manifest and trust semantics.
- The wiki targets v0.7.0; later behavior must be versioned rather than silently rewriting historical guarantees.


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




## Совместимость и ошибки

- Do not interpret documentation availability as proof of runtime language support.
- Do not copy old private host APIs into new packages.
- Do not treat a wiki translation as authority over repository source.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> Имена API, ключи manifest, форматы файлов и семантика trust канонически определены исходным кодом репозитория. При конфликте действует контракт исходного кода.

## Связанные страницы

[Home](RU-Home) · [Getting Started](RU-Getting-Started) · [User Guide](RU-User-Guide) · [Architecture](RU-Architecture) · [Content System](RU-Content-System) · [Developer Guide](RU-Developer-Guide) · [Package & SDK](RU-Package-SDK) · [Host Services](RU-Host-Services) · [Plugin Levels](RU-Plugin-Levels) · [Theme & Localization](RU-Theme-Localization) · [Localization](RU-Localization) · [Save & Lifecycle](RU-Save-Lifecycle) · [Save System](RU-Save-System) · [Publisher Trust & Security](RU-Trust-Security) · [Security Model](RU-Security-Model) · [Build & Troubleshooting](RU-Build-Troubleshooting) · [Testing & QA](RU-Testing-QA) · [Licensing & Publishing](RU-Licensing-Publishing) · [FAQ](RU-FAQ) · [Version 0.7.0](RU-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
