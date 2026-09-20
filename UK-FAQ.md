# FAQ — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Ця сторінка докладно описує FAQ у LeoMiniGames v0.7.0. Вона поєднує практичні кроки для користувачів, розробників, видавців і супроводжувачів із точними правилами runtime та пакетів.

**Ця мова підтримується застосунком v0.7.0.**

Головне правило v0.7.0 — не ламати підтримуваний legacy-контент і переводити новий контент на scoped host services, узгодження capabilities та явну валідацію.

Перед завершенням зміни потрібно перевірити runtime-поведінку, ресурси, локалізацію, збереження, lifecycle, введення, аудіо та відповідний шлях пакування desktop/mobile.

## Обсяг і призначення

> **Українська · v0.7.0 core documentation**

FAQ охоплює часті питання щодо сумісності, saves, тем, trust, audio, пакетів і validation v0.7.0.

## Опорні контракти v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Канонічні технічні посилання

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Пов’язані основні сторінки

- [Посібник користувача](UK-User-Guide)
- [Посібник розробника](UK-Developer-Guide)
- [Збірка й усунення проблем](UK-Build-Troubleshooting)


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

1. Start with the localized answer.
2. Open the linked detailed page for implementation.
3. For exact identifiers or security semantics, consult the canonical source reference.
4. If behavior differs at runtime, capture version/platform/package diagnostics and report the reproducible case.

## Точний контракт v0.7.0

Short answers to recurring questions about packages, levels, save/settings, themes, languages, publisher trust, platform support and releases.

- rcc-v1 remains the normal package format.
- Missing api_version identifies supported legacy behavior rather than automatic rejection.
- GameSave is for gameplay state; GameSettings is for preferences.
- Level 2 is sufficient for many substantial 2D games.
- Themes cannot execute code or alter gameplay rules.
- Manifest claims cannot self-grant Official/Verified/Native trust.
- CI coverage is not the same as real-device verification.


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




## Сумісність і помилки

- Do not rely on outdated screenshots or old private APIs.
- Do not treat a documentation translation as a license or security authorization.
- Do not assume every future language listed in the wiki ships in v0.7.0.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> Назви API, ключі manifest, формати файлів і семантика trust канонічно визначені вихідним кодом репозиторію. У разі конфлікту діє контракт вихідного коду.

## Пов’язані сторінки

[Home](UK-Home) · [Getting Started](UK-Getting-Started) · [User Guide](UK-User-Guide) · [Architecture](UK-Architecture) · [Content System](UK-Content-System) · [Developer Guide](UK-Developer-Guide) · [Package & SDK](UK-Package-SDK) · [Host Services](UK-Host-Services) · [Plugin Levels](UK-Plugin-Levels) · [Theme & Localization](UK-Theme-Localization) · [Localization](UK-Localization) · [Save & Lifecycle](UK-Save-Lifecycle) · [Save System](UK-Save-System) · [Publisher Trust & Security](UK-Trust-Security) · [Security Model](UK-Security-Model) · [Build & Troubleshooting](UK-Build-Troubleshooting) · [Testing & QA](UK-Testing-QA) · [Licensing & Publishing](UK-Licensing-Publishing) · [FAQ](UK-FAQ) · [Version 0.7.0](UK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-FAQ) · [🌐](Languages)
