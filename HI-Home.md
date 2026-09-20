# मुखपृष्ठ — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

यह पृष्ठ LeoMiniGames v0.7.0 के लिए Home का विस्तृत दस्तावेज़ है। इसमें उपयोगकर्ताओं, डेवलपर्स, प्रकाशकों और maintainers के व्यावहारिक चरणों को सटीक runtime और package नियमों के साथ जोड़ा गया है।

**यह भाषा v0.7.0 एप्लिकेशन में समर्थित है।**

v0.7.0 का मुख्य नियम समर्थित legacy सामग्री को बिना तोड़े नई सामग्री को scoped host services, capability negotiation और स्पष्ट validation की ओर ले जाना है।

किसी बदलाव को पूर्ण मानने से पहले runtime व्यवहार, resources, localization, persistence, lifecycle, input, audio और संबंधित desktop/mobile packaging मार्ग की जाँच करें।

## दायरा और उद्देश्य

> **हिन्दी · v0.7.0 core documentation**

LeoMiniGames Qt 6 / Qt Quick पर आधारित मॉड्यूलर मिनी-गेम launcher, runtime और content ecosystem है। यह भाषा केंद्र v0.7.0 के user, developer और technical reference दस्तावेज़ों को एक जगह रखता है।

## संबंधित मुख्य पेज

- [शुरुआत](HI-Getting-Started)
- [उपयोगकर्ता गाइड](HI-User-Guide)
- [आर्किटेक्चर](HI-Architecture)
- [डेवलपर गाइड](HI-Developer-Guide)
- [पैकेज और SDK](HI-Package-SDK)
- [थीम और स्थानीयकरण](HI-Theme-Localization)
- [सेव और लाइफसाइकल](HI-Save-Lifecycle)
- [विश्वास और सुरक्षा](HI-Trust-Security)
- [बिल्ड और समस्या समाधान](HI-Build-Troubleshooting)
- [FAQ](HI-FAQ)
- [v0.7.0](HI-Version-0.7.0)

## अनुवाद स्थिति

Core-page coverage: **complete for the current v0.7.0 application locale set**. Deep API/ABI specifications remain canonical in English so exact contracts do not drift between translations. Native-speaker review is still welcome for wording improvements.

## कैनोनिकल तकनीकी संदर्भ

- [English canonical technical home](EN-Home)
- [Documentation map](Documentation-Map)

## संबंधित मुख्य पेज

- [शुरुआत](HI-Getting-Started)
- [उपयोगकर्ता गाइड](HI-User-Guide)
- [डेवलपर गाइड](HI-Developer-Guide)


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

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## सटीक v0.7.0 अनुबंध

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




## संगतता और विफलता स्थितियाँ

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
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> API नाम, manifest keys, file formats और trust semantics के लिए repository source canonical है। टकराव होने पर source contract मान्य होगा।

## संबंधित पृष्ठ

[Home](HI-Home) · [Getting Started](HI-Getting-Started) · [User Guide](HI-User-Guide) · [Architecture](HI-Architecture) · [Content System](HI-Content-System) · [Developer Guide](HI-Developer-Guide) · [Package & SDK](HI-Package-SDK) · [Host Services](HI-Host-Services) · [Plugin Levels](HI-Plugin-Levels) · [Theme & Localization](HI-Theme-Localization) · [Localization](HI-Localization) · [Save & Lifecycle](HI-Save-Lifecycle) · [Save System](HI-Save-System) · [Publisher Trust & Security](HI-Trust-Security) · [Security Model](HI-Security-Model) · [Build & Troubleshooting](HI-Build-Troubleshooting) · [Testing & QA](HI-Testing-QA) · [Licensing & Publishing](HI-Licensing-Publishing) · [FAQ](HI-FAQ) · [Version 0.7.0](HI-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
