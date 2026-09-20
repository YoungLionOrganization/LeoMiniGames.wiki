# Пакети та SDK — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Ця сторінка докладно описує Package & SDK у LeoMiniGames v0.7.0. Вона поєднує практичні кроки для користувачів, розробників, видавців і супроводжувачів із точними правилами runtime та пакетів.

**Ця мова підтримується застосунком v0.7.0.**

Головне правило v0.7.0 — не ламати підтримуваний legacy-контент і переводити новий контент на scoped host services, узгодження capabilities та явну валідацію.

Перед завершенням зміни потрібно перевірити runtime-поведінку, ресурси, локалізацію, збереження, lifecycle, введення, аудіо та відповідний шлях пакування desktop/mobile.

## Обсяг і призначення

> **Українська · v0.7.0 core documentation**

Завантажувані ігри та моди зберігають rcc-v1. Сучасні пакети використовують канонічний resource prefix та необов’язкові v0.7 metadata; manifest не може сам надати Verified, Official або Native/L3.

## Опорні контракти v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Канонічні технічні посилання

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Пов’язані основні сторінки

- [Посібник розробника](UK-Developer-Guide)
- [Архітектура](UK-Architecture)
- [Довіра та безпека](UK-Trust-Security)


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

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## Точний контракт v0.7.0

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

- The package format remains rcc-v1 for compatibility.
- Canonical internal RCC prefix is /; host mount becomes /mods/<id>.
- Legacy /mods/<id> prefixes are accepted only when fully namespace-contained.
- Modern fields include api_version, required_capabilities and optional save/settings/i18n metadata.
- schemas/plugin-manifest.schema.json is the machine-readable manifest schema.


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
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
sfx/

Runtime mount:
qrc:/mods/<id>/manifest.json
qrc:/mods/<id>/Main.qml
```

```bash
rcc -binary mod.qrc -o <id>-<version>.rcc
```


## Сумісність і помилки

- Never bake unrelated host namespaces such as /themes into a game RCC.
- Do not reinterpret legacy generic capabilities as hard v0.7 requirements.
- Do not treat plugin_level in the manifest as trust evidence.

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

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)
- [`mod-sdk/README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/mod-sdk/README.md)

> Назви API, ключі manifest, формати файлів і семантика trust канонічно визначені вихідним кодом репозиторію. У разі конфлікту діє контракт вихідного коду.

## Пов’язані сторінки

[Home](UK-Home) · [Getting Started](UK-Getting-Started) · [User Guide](UK-User-Guide) · [Architecture](UK-Architecture) · [Content System](UK-Content-System) · [Developer Guide](UK-Developer-Guide) · [Package & SDK](UK-Package-SDK) · [Host Services](UK-Host-Services) · [Plugin Levels](UK-Plugin-Levels) · [Theme & Localization](UK-Theme-Localization) · [Localization](UK-Localization) · [Save & Lifecycle](UK-Save-Lifecycle) · [Save System](UK-Save-System) · [Publisher Trust & Security](UK-Trust-Security) · [Security Model](UK-Security-Model) · [Build & Troubleshooting](UK-Build-Troubleshooting) · [Testing & QA](UK-Testing-QA) · [Licensing & Publishing](UK-Licensing-Publishing) · [FAQ](UK-FAQ) · [Version 0.7.0](UK-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
