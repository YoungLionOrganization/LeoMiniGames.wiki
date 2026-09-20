# डेवलपर गाइड — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

यह पृष्ठ LeoMiniGames v0.7.0 के लिए Developer Guide का विस्तृत दस्तावेज़ है। इसमें उपयोगकर्ताओं, डेवलपर्स, प्रकाशकों और maintainers के व्यावहारिक चरणों को सटीक runtime और package नियमों के साथ जोड़ा गया है।

**यह भाषा v0.7.0 एप्लिकेशन में समर्थित है।**

v0.7.0 का मुख्य नियम समर्थित legacy सामग्री को बिना तोड़े नई सामग्री को scoped host services, capability negotiation और स्पष्ट validation की ओर ले जाना है।

किसी बदलाव को पूर्ण मानने से पहले runtime व्यवहार, resources, localization, persistence, lifecycle, input, audio और संबंधित desktop/mobile packaging मार्ग की जाँच करें।

## दायरा और उद्देश्य

> **हिन्दी · v0.7.0 core documentation**

Game/mod authors को अलग save, theme, i18n, audio या lifecycle system बनाने के बजाय host services उपयोग करने चाहिए। Legacy packages मान्य रहते हैं; modern packages API/capability requirements घोषित कर सकते हैं।

## v0.7.0 अनुबंध आधार

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## कैनोनिकल तकनीकी संदर्भ

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## संबंधित मुख्य पेज

- [पैकेज और SDK](HI-Package-SDK)
- [थीम और स्थानीयकरण](HI-Theme-Localization)
- [सेव और लाइफसाइकल](HI-Save-Lifecycle)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## स्थानीयकृत अनुबंध सारांश

v0.7.0 में समर्थित v0.5/v0.6 RCC पैकेज `api_version` न होने पर भी मान्य रहते हैं; आधुनिक पैकेज `api_version` और `required_capabilities` पर negotiation करते हैं। नए RCC पैकेज आंतरिक prefix `/` उपयोग करते हैं और host उन्हें `qrc:/mods/<id>/` के नीचे mount करता है; ऐतिहासिक `/mods/<id>` layout तभी स्वीकार होता है जब namespace पूरी तरह पैकेज के भीतर सीमित हो। External QML अलग `QQmlEngine` में game-scoped facades के साथ चलता है; इससे privilege कम होता है, लेकिन यह process sandbox नहीं है। टिकाऊ game state `GameSave` में, preferences `GameSettings` में रहते हैं, और Official/Verified/Native-L3 trust authoritative YoungLion metadata से आता है, `manifest.json` से नहीं। Audio और haptics optional capabilities हैं और failure पर सुरक्षित रूप से degrade होने चाहिए।

## रिलीज़ और QA अपेक्षाएँ

प्रकाशन से पहले QML parsing/resources, `save → disk → reload → restore`, background/foreground और महत्वपूर्ण action के तुरंत बाद close, runtime language/theme switching, placeholder parity, desktop mouse/keyboard और mobile touch/safe-area paths, audio/haptics fallback, RCC namespace और trust metadata जाँचें। CI, static validators, simulators और cross-build evidence देते हैं, लेकिन real-device QA का स्थान नहीं लेते।

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## व्यावहारिक कार्यप्रवाह

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## सटीक v0.7.0 अनुबंध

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


## संगतता और विफलता स्थितियाँ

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> API नाम, manifest keys, file formats और trust semantics के लिए repository source canonical है। टकराव होने पर source contract मान्य होगा।

## संबंधित पृष्ठ

[Home](HI-Home) · [Getting Started](HI-Getting-Started) · [User Guide](HI-User-Guide) · [Architecture](HI-Architecture) · [Content System](HI-Content-System) · [Developer Guide](HI-Developer-Guide) · [Package & SDK](HI-Package-SDK) · [Host Services](HI-Host-Services) · [Plugin Levels](HI-Plugin-Levels) · [Theme & Localization](HI-Theme-Localization) · [Localization](HI-Localization) · [Save & Lifecycle](HI-Save-Lifecycle) · [Save System](HI-Save-System) · [Publisher Trust & Security](HI-Trust-Security) · [Security Model](HI-Security-Model) · [Build & Troubleshooting](HI-Build-Troubleshooting) · [Testing & QA](HI-Testing-QA) · [Licensing & Publishing](HI-Licensing-Publishing) · [FAQ](HI-FAQ) · [Version 0.7.0](HI-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
