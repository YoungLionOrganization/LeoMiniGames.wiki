# Magyar — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Ez az oldal részletesen dokumentálja a(z) Home témát a LeoMiniGames v0.7.0-hoz, gyakorlati lépésekkel és pontos runtime- és csomagszabályokkal.

**A dokumentáció teljes ezen a nyelven, de az alkalmazás nyelvi támogatása tervezett, és v0.7.0 alatt nem tekintjük támogatottnak.**

A fő elv a támogatott legacy tartalom megőrzése, miközben az új tartalom scoped host services, capability negotiation és explicit validáció használatára épül.

A módosítás lezárása előtt ellenőrizni kell a runtime viselkedést, erőforrásokat, lokalizációt, persistence-t, lifecycle-t, inputot, audiót és a megfelelő desktop/mobile csomagolást.

## Hatókör és cél

> **Planned documentation locale · v0.7.0**

Ez a nyelv elő van készítve a dokumentáció jövőbeli bővítéséhez. A LeoMiniGames v0.7.0 még nem jelöli aktuális alkalmazásnyelvként.

This page exists so the wiki naming scheme and future translation workflow do not need to be redesigned later. Until application/runtime support is added and validated, use the current supported-language documentation or the canonical English technical reference.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Translation guide](Translation-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalizált szerződés-összefoglaló

A v0.7.0-ban a támogatott v0.5/v0.6 RCC csomagok `api_version` nélkül is érvényesek maradnak; a modern csomagok az `api_version` és `required_capabilities` alapján egyeztetnek. Az új RCC-k belső `/` prefixet használnak, és a host a `qrc:/mods/<id>/` alá mountolja őket; a történeti `/mods/<id>` elrendezés csak teljesen zárt namespace esetén fogadható el. A külső QML külön `QQmlEngine`-ben, game-scoped facade-okkal fut; ez csökkenti a jogosultságokat, de nem process sandbox. A tartós játékállapot a `GameSave`, a beállítások a `GameSettings` feladatai. Az Official/Verified/Native-L3 trust autoritatív YoungLion metadatából származik, nem a `manifest.json`-ból. Az audio és haptics opcionális capability, és biztonságosan kell hibázniuk.

## Release- és QA-elvárások

Publikálás előtt ellenőrizd a QML/resources működését, a `save → disk → reload → restore` láncot, a background/foreground és fontos művelet utáni azonnali bezárás eseteit, a runtime nyelv-/témaváltást, placeholder parity-t, desktop mouse/keyboard és mobile touch/safe-area útvonalakat, audio/haptics fallbacket, RCC namespace-t és trust metadata-t. A CI, statikus validatorok, simulatorok és cross-buildek bizonyítékot adnak, de nem helyettesítik a valódi eszközös QA-t.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Gyakorlati munkafolyamat

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Pontos v0.7.0 szerződés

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




## Kompatibilitás és hibák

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

## Kiadási ellenőrzőlista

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

> Az API-nevek, manifest keys, fájlformátumok és trust semantics kanonikus forrása a repository source. Ütközés esetén a source contract érvényes.

## Kapcsolódó oldalak

[Home](HU-Home) · [Getting Started](HU-Getting-Started) · [User Guide](HU-User-Guide) · [Architecture](HU-Architecture) · [Content System](HU-Content-System) · [Developer Guide](HU-Developer-Guide) · [Package & SDK](HU-Package-SDK) · [Host Services](HU-Host-Services) · [Plugin Levels](HU-Plugin-Levels) · [Theme & Localization](HU-Theme-Localization) · [Localization](HU-Localization) · [Save & Lifecycle](HU-Save-Lifecycle) · [Save System](HU-Save-System) · [Publisher Trust & Security](HU-Trust-Security) · [Security Model](HU-Security-Model) · [Build & Troubleshooting](HU-Build-Troubleshooting) · [Testing & QA](HU-Testing-QA) · [Licensing & Publishing](HU-Licensing-Publishing) · [FAQ](HU-FAQ) · [Version 0.7.0](HU-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
