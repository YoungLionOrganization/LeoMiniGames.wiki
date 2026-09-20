# Developer Guide — Filipino — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Detalyadong dinodokumento ng pahinang ito ang Developer Guide para sa LeoMiniGames v0.7.0 at pinagsasama ang praktikal na hakbang sa eksaktong runtime at package rules.

**Kumpleto ang dokumentasyon sa wikang ito, ngunit nakaplano pa ang language support ng application at hindi ito ipinapakitang suportado sa v0.7.0.**

Ang pangunahing prinsipyo ay panatilihin ang suportadong legacy content at gamitin sa bagong content ang scoped host services, capability negotiation, at malinaw na validation.

Bago ituring na kumpleto ang pagbabago, i-validate ang runtime behavior, resources, localization, persistence, lifecycle, input, audio, at kaugnay na desktop/mobile packaging path.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Naka-localize na buod ng kontrata

Sa v0.7.0, nananatiling valid ang suportadong v0.5/v0.6 RCC packages kahit walang `api_version`; ang modern packages ay nakikipag-negotiate gamit ang `api_version` at `required_capabilities`. Gumagamit ang bagong RCC ng internal prefix `/` at mina-mount ito ng host sa `qrc:/mods/<id>/`; ang makasaysayang `/mods/<id>` layout ay tinatanggap lamang kapag ganap na nakapaloob ang namespace sa package. Ang external QML ay tumatakbo sa hiwalay na `QQmlEngine` na may game-scoped facades; binabawasan nito ang privilege ngunit hindi ito process sandbox. Ang durable game state ay para sa `GameSave`, preferences sa `GameSettings`, at ang Official/Verified/Native-L3 trust ay galing sa authoritative YoungLion metadata, hindi sa `manifest.json`. Optional capabilities ang audio at haptics at dapat ligtas ang failure behavior.

## Mga inaasahan sa release at QA

Bago mag-publish, i-verify ang QML/resources, `save → disk → reload → restore`, background/foreground at agarang pagsara matapos ang mahalagang aksyon, runtime language/theme switching, placeholder parity, desktop mouse/keyboard at mobile touch/safe-area, audio/haptics fallback, RCC namespace at trust metadata. Evidence ang CI, static validators, simulators at cross-builds, ngunit hindi kapalit ng QA sa totoong device.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktikal na daloy ng trabaho

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Eksaktong kontrata ng v0.7.0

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


## Compatibility at mga failure case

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

## Release checklist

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

> Canonical sa repository source ang API names, manifest keys, file formats, at trust semantics. Kapag may conflict, source contract ang masusunod.

## Mga kaugnay na pahina

[Home](FIL-Home) · [Getting Started](FIL-Getting-Started) · [User Guide](FIL-User-Guide) · [Architecture](FIL-Architecture) · [Content System](FIL-Content-System) · [Developer Guide](FIL-Developer-Guide) · [Package & SDK](FIL-Package-SDK) · [Host Services](FIL-Host-Services) · [Plugin Levels](FIL-Plugin-Levels) · [Theme & Localization](FIL-Theme-Localization) · [Localization](FIL-Localization) · [Save & Lifecycle](FIL-Save-Lifecycle) · [Save System](FIL-Save-System) · [Publisher Trust & Security](FIL-Trust-Security) · [Security Model](FIL-Security-Model) · [Build & Troubleshooting](FIL-Build-Troubleshooting) · [Testing & QA](FIL-Testing-QA) · [Licensing & Publishing](FIL-Licensing-Publishing) · [FAQ](FIL-FAQ) · [Version 0.7.0](FIL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
