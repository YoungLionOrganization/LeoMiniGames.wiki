# Version 0.7.0 — Magyar — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Ez az oldal részletesen dokumentálja a(z) Version 0.7.0 témát a LeoMiniGames v0.7.0-hoz, gyakorlati lépésekkel és pontos runtime- és csomagszabályokkal.

**A dokumentáció teljes ezen a nyelven, de az alkalmazás nyelvi támogatása tervezett, és v0.7.0 alatt nem tekintjük támogatottnak.**

A fő elv a támogatott legacy tartalom megőrzése, miközben az új tartalom scoped host services, capability negotiation és explicit validáció használatára épül.

A módosítás lezárása előtt ellenőrizni kell a runtime viselkedést, erőforrásokat, lokalizációt, persistence-t, lifecycle-t, inputot, audiót és a megfelelő desktop/mobile csomagolást.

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

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Pontos v0.7.0 szerződés

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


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

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> Az API-nevek, manifest keys, fájlformátumok és trust semantics kanonikus forrása a repository source. Ütközés esetén a source contract érvényes.

## Kapcsolódó oldalak

[Home](HU-Home) · [Getting Started](HU-Getting-Started) · [User Guide](HU-User-Guide) · [Architecture](HU-Architecture) · [Content System](HU-Content-System) · [Developer Guide](HU-Developer-Guide) · [Package & SDK](HU-Package-SDK) · [Host Services](HU-Host-Services) · [Plugin Levels](HU-Plugin-Levels) · [Theme & Localization](HU-Theme-Localization) · [Localization](HU-Localization) · [Save & Lifecycle](HU-Save-Lifecycle) · [Save System](HU-Save-System) · [Publisher Trust & Security](HU-Trust-Security) · [Security Model](HU-Security-Model) · [Build & Troubleshooting](HU-Build-Troubleshooting) · [Testing & QA](HU-Testing-QA) · [Licensing & Publishing](HU-Licensing-Publishing) · [FAQ](HU-FAQ) · [Version 0.7.0](HU-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
