# शुरुआत — LeoMiniGames v0.7.0

> **हिन्दी · LeoMiniGames v0.7.0 · runtime supported**

यह पृष्ठ LeoMiniGames v0.7.0 के लिए Getting Started का विस्तृत दस्तावेज़ है। इसमें उपयोगकर्ताओं, डेवलपर्स, प्रकाशकों और maintainers के व्यावहारिक चरणों को सटीक runtime और package नियमों के साथ जोड़ा गया है।

**यह भाषा v0.7.0 एप्लिकेशन में समर्थित है।**

v0.7.0 का मुख्य नियम समर्थित legacy सामग्री को बिना तोड़े नई सामग्री को scoped host services, capability negotiation और स्पष्ट validation की ओर ले जाना है।

किसी बदलाव को पूर्ण मानने से पहले runtime व्यवहार, resources, localization, persistence, lifecycle, input, audio और संबंधित desktop/mobile packaging मार्ग की जाँच करें।

## दायरा और उद्देश्य

> **हिन्दी · v0.7.0 core documentation**

यह पेज repository से एक काम करने वाले v0.7.0 environment तक का रास्ता बताता है और runtime, build तथा content package requirements को अलग रखता है।

## v0.7.0 अनुबंध आधार

- **Application:** LeoMiniGames v0.7.0
- **Platforms:** Windows · Linux · Android · iOS/iPadOS · macOS
- **Minimum Qt API floor:** Qt 6.5+
- **Local development:** Qt 6.11.1 supported
- **Content:** built-ins · RCC games/mods · themes · reviewed Native/L3

## कैनोनिकल तकनीकी संदर्भ

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)

## संबंधित मुख्य पेज

- [उपयोगकर्ता गाइड](HI-User-Guide)
- [बिल्ड और समस्या समाधान](HI-Build-Troubleshooting)
- [v0.7.0](HI-Version-0.7.0)

<!-- LMG-WIKI-EXPANDED-V3 -->

## व्यावहारिक कार्यप्रवाह

1. Install or run the correct platform artifact.
2. Open the Library and verify built-in games load.
3. Set language, sound and animation preferences.
4. For external content, use the reviewed catalog or Developer Lab rather than copying files into arbitrary host paths.
5. If developing a package, build an RCC with rcc -binary and validate manifest/resources before mounting.

## सटीक v0.7.0 अनुबंध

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




## संगतता और विफलता स्थितियाँ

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

## रिलीज़ जाँच सूची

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

> API नाम, manifest keys, file formats और trust semantics के लिए repository source canonical है। टकराव होने पर source contract मान्य होगा।

## संबंधित पृष्ठ

[Home](HI-Home) · [Getting Started](HI-Getting-Started) · [User Guide](HI-User-Guide) · [Architecture](HI-Architecture) · [Content System](HI-Content-System) · [Developer Guide](HI-Developer-Guide) · [Package & SDK](HI-Package-SDK) · [Host Services](HI-Host-Services) · [Plugin Levels](HI-Plugin-Levels) · [Theme & Localization](HI-Theme-Localization) · [Localization](HI-Localization) · [Save & Lifecycle](HI-Save-Lifecycle) · [Save System](HI-Save-System) · [Publisher Trust & Security](HI-Trust-Security) · [Security Model](HI-Security-Model) · [Build & Troubleshooting](HI-Build-Troubleshooting) · [Testing & QA](HI-Testing-QA) · [Licensing & Publishing](HI-Licensing-Publishing) · [FAQ](HI-FAQ) · [Version 0.7.0](HI-Version-0.7.0)
