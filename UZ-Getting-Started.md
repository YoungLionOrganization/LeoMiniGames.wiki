# Getting Started — Oʻzbekcha — LeoMiniGames v0.7.0

> **Oʻzbekcha · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Bu sahifa LeoMiniGames v0.7.0 uchun Getting Started mavzusini batafsil hujjatlashtiradi va amaliy qadamlarni aniq runtime hamda package qoidalari bilan birlashtiradi.

**Hujjatlar bu tilda toʻliq, ammo ilovaning til qoʻllab-quvvatlashi rejalashtirilgan va v0.7.0 uchun mavjud deb daʼvo qilinmaydi.**

Asosiy tamoyil qoʻllab-quvvatlanadigan legacy kontentni saqlash va yangi kontentda scoped host services, capability negotiation hamda aniq validation ishlatishdir.

Oʻzgarish tugallangan deb hisoblanishidan oldin runtime xatti-harakati, resources, localization, persistence, lifecycle, input, audio va tegishli desktop/mobile packaging yoʻlini tekshiring.

## Qamrov va maqsad

Installation, first run, library navigation, offline built-ins, market content, settings and the minimum developer entry path.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Amaliy ish jarayoni

1. Install or run the correct platform artifact.
2. Open the Library and verify built-in games load.
3. Set language, sound and animation preferences.
4. For external content, use the reviewed catalog or Developer Lab rather than copying files into arbitrary host paths.
5. If developing a package, build an RCC with rcc -binary and validate manifest/resources before mounting.

## Aniq v0.7.0 shartnomasi

Installation, first run, library navigation, offline built-ins, market content, settings and the minimum developer entry path.

- LeoMiniGames is a Qt 6 / Qt Quick modular launcher and game runtime.
- Built-in games are compiled plugins; downloaded games/mods are normally RCC/QML packages.
- Windows, Linux, Android, iOS and macOS are target platforms, but CI coverage is not the same as physical-device verification.
- New package developers should start from mod-sdk/ExampleModernMod; legacy compatibility examples remain available.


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




## Moslik va xato holatlari

- A package that builds can still fail at QML runtime.
- Qt Multimedia may be unavailable; audio failure must remain non-fatal.
- Mobile requires touch/safe-area/lifecycle verification in addition to desktop testing.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Reliz tekshiruv roʻyxati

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
- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)

> API nomlari, manifest keys, file formats va trust semantics repository source ichida kanonikdir. Ziddiyat bo‘lsa source contract ustun.

## Bogʻliq sahifalar

[Home](UZ-Home) · [Getting Started](UZ-Getting-Started) · [User Guide](UZ-User-Guide) · [Architecture](UZ-Architecture) · [Content System](UZ-Content-System) · [Developer Guide](UZ-Developer-Guide) · [Package & SDK](UZ-Package-SDK) · [Host Services](UZ-Host-Services) · [Plugin Levels](UZ-Plugin-Levels) · [Theme & Localization](UZ-Theme-Localization) · [Localization](UZ-Localization) · [Save & Lifecycle](UZ-Save-Lifecycle) · [Save System](UZ-Save-System) · [Publisher Trust & Security](UZ-Trust-Security) · [Security Model](UZ-Security-Model) · [Build & Troubleshooting](UZ-Build-Troubleshooting) · [Testing & QA](UZ-Testing-QA) · [Licensing & Publishing](UZ-Licensing-Publishing) · [FAQ](UZ-FAQ) · [Version 0.7.0](UZ-Version-0.7.0)
