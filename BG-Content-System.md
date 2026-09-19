# Content System — Български — LeoMiniGames v0.7.0

> **Български · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Тази страница описва подробно Content System за LeoMiniGames v0.7.0 и съчетава практически стъпки с точните правила за runtime и пакети.

**Документацията е пълна на този език, но езиковата поддръжка в приложението е планирана и не се заявява за v0.7.0.**

Основният принцип е да се запази поддържаното legacy съдържание, а новото съдържание да използва scoped host services, capability negotiation и ясна валидация.

Преди промяната да се счита за завършена, проверете runtime поведението, ресурсите, локализацията, persistence, lifecycle, input, audio и съответното desktop/mobile пакетиране.

## Обхват и цел

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практически работен процес

1. Choose the lowest privilege content type that can implement the game.
2. Use RCC Level 1/2 for normal Qt Quick content.
3. Use host services instead of duplicating theme/save/i18n systems.
4. Request Native/L3 only when native libraries or heavy native simulation are actually required.
5. Package, validate, test and publish through the appropriate trust path.

## Точен договор v0.7.0

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

- Built-in games are host-shipped compiled plugins.
- RCC games/mods are the preferred downloadable sandboxed content format.
- Themes are data-only RCC packages under /theme and must not execute QML/JS/native code.
- Developer RCCs are local/session-only and cannot self-escalate trust.
- Native/L3 is separately reviewed and policy-controlled.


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




## Съвместимост и грешки

- Plugin level is a trust/capability boundary, not a quality score.
- A theme must not modify gameplay rules.
- A manifest can request capabilities but cannot mint Official/Verified/Native status.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)
- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)

> API имената, manifest ключовете, файловите формати и trust семантиката са канонични в source кода на repository. При конфликт важи source contract.

## Свързани страници

[Home](BG-Home) · [Getting Started](BG-Getting-Started) · [User Guide](BG-User-Guide) · [Architecture](BG-Architecture) · [Content System](BG-Content-System) · [Developer Guide](BG-Developer-Guide) · [Package & SDK](BG-Package-SDK) · [Host Services](BG-Host-Services) · [Plugin Levels](BG-Plugin-Levels) · [Theme & Localization](BG-Theme-Localization) · [Localization](BG-Localization) · [Save & Lifecycle](BG-Save-Lifecycle) · [Save System](BG-Save-System) · [Publisher Trust & Security](BG-Trust-Security) · [Security Model](BG-Security-Model) · [Build & Troubleshooting](BG-Build-Troubleshooting) · [Testing & QA](BG-Testing-QA) · [Licensing & Publishing](BG-Licensing-Publishing) · [FAQ](BG-FAQ) · [Version 0.7.0](BG-Version-0.7.0)
