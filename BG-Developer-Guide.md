# Developer Guide — Български — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Тази страница описва подробно Developer Guide за LeoMiniGames v0.7.0 и съчетава практически стъпки с точните правила за runtime и пакети.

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

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Точен договор v0.7.0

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


## Съвместимост и грешки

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> API имената, manifest ключовете, файловите формати и trust семантиката са канонични в source кода на repository. При конфликт важи source contract.

## Свързани страници

[Home](BG-Home) · [Getting Started](BG-Getting-Started) · [User Guide](BG-User-Guide) · [Architecture](BG-Architecture) · [Content System](BG-Content-System) · [Developer Guide](BG-Developer-Guide) · [Package & SDK](BG-Package-SDK) · [Host Services](BG-Host-Services) · [Plugin Levels](BG-Plugin-Levels) · [Theme & Localization](BG-Theme-Localization) · [Localization](BG-Localization) · [Save & Lifecycle](BG-Save-Lifecycle) · [Save System](BG-Save-System) · [Publisher Trust & Security](BG-Trust-Security) · [Security Model](BG-Security-Model) · [Build & Troubleshooting](BG-Build-Troubleshooting) · [Testing & QA](BG-Testing-QA) · [Licensing & Publishing](BG-Licensing-Publishing) · [FAQ](BG-FAQ) · [Version 0.7.0](BG-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
