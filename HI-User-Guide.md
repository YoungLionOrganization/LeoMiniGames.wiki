# उपयोगकर्ता गाइड — LeoMiniGames v0.7.0

> **हिन्दी · LeoMiniGames v0.7.0 · runtime supported**

यह पृष्ठ LeoMiniGames v0.7.0 के लिए User Guide का विस्तृत दस्तावेज़ है। इसमें उपयोगकर्ताओं, डेवलपर्स, प्रकाशकों और maintainers के व्यावहारिक चरणों को सटीक runtime और package नियमों के साथ जोड़ा गया है।

**यह भाषा v0.7.0 एप्लिकेशन में समर्थित है।**

v0.7.0 का मुख्य नियम समर्थित legacy सामग्री को बिना तोड़े नई सामग्री को scoped host services, capability negotiation और स्पष्ट validation की ओर ले जाना है।

किसी बदलाव को पूर्ण मानने से पहले runtime व्यवहार, resources, localization, persistence, lifecycle, input, audio और संबंधित desktop/mobile packaging मार्ग की जाँच करें।

## दायरा और उद्देश्य

> **हिन्दी · v0.7.0 core documentation**

यह guide Library, installed content, market packages, themes, settings और offline behavior समझाता है तथा app preferences और persistent game state के बीच अंतर स्पष्ट करता है।

## v0.7.0 अनुबंध आधार

- **Library:** built-in + installed external content
- **Market:** catalog content is verified before activation
- **Themes:** exactly one active theme; runtime fallback exists
- **Settings:** application/game preferences are separate from gameplay saves
- **Offline:** built-in games and installed packages can work without continuous network access when their own features allow it

## कैनोनिकल तकनीकी संदर्भ

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)

## संबंधित मुख्य पेज

- [शुरुआत](HI-Getting-Started)
- [थीम और स्थानीयकरण](HI-Theme-Localization)
- [सेव और लाइफसाइकल](HI-Save-Lifecycle)

<!-- LMG-WIKI-EXPANDED-V3 -->

## व्यावहारिक कार्यप्रवाह

1. Select a game from Library and launch it.
2. Use Settings for language, audio and visual preferences.
3. Use Mods/Explore for reviewed external packages.
4. Use Theme Market to install/apply themes.
5. If a package fails, capture diagnostics with game ID/version and platform while removing secrets.

## सटीक v0.7.0 अनुबंध

Daily use of Library, games, mods, themes, settings, updates, local persistence and diagnostics without exposing internal developer-only concepts unnecessarily.

- Library presents built-in and installed content through a common host.
- Theme Market is separate from game/mod packages; only one active theme is applied at a time.
- Application settings and game progress are different persistence domains.
- Catalog packages are integrity-checked before installation.
- Developer-local RCC mounts are session-oriented and should not replace normal installed content.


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

- Removing app settings is not equivalent to deleting game saves.
- An Unverified package is not automatically malicious, but it lacks authoritative publisher verification.
- A CI artifact is not automatically signed/notarized for public distribution.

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
- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)

> API नाम, manifest keys, file formats और trust semantics के लिए repository source canonical है। टकराव होने पर source contract मान्य होगा।

## संबंधित पृष्ठ

[Home](HI-Home) · [Getting Started](HI-Getting-Started) · [User Guide](HI-User-Guide) · [Architecture](HI-Architecture) · [Content System](HI-Content-System) · [Developer Guide](HI-Developer-Guide) · [Package & SDK](HI-Package-SDK) · [Host Services](HI-Host-Services) · [Plugin Levels](HI-Plugin-Levels) · [Theme & Localization](HI-Theme-Localization) · [Localization](HI-Localization) · [Save & Lifecycle](HI-Save-Lifecycle) · [Save System](HI-Save-System) · [Publisher Trust & Security](HI-Trust-Security) · [Security Model](HI-Security-Model) · [Build & Troubleshooting](HI-Build-Troubleshooting) · [Testing & QA](HI-Testing-QA) · [Licensing & Publishing](HI-Licensing-Publishing) · [FAQ](HI-FAQ) · [Version 0.7.0](HI-Version-0.7.0)
