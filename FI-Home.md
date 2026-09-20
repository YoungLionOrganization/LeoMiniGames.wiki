# Suomi — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Tämä sivu dokumentoi Home-aiheen LeoMiniGames v0.7.0:ssa yksityiskohtaisesti ja yhdistää käytännön vaiheet tarkkoihin runtime- ja pakettisääntöihin.

**Dokumentaatio on tällä kielellä täydellinen, mutta sovelluksen kielituki on suunnitteilla eikä sitä ilmoiteta v0.7.0-tuetuksi.**

Pääperiaate on säilyttää tuettu legacy-sisältö ja käyttää uudessa sisällössä scoped host services -palveluja, capability negotiation -mallia ja selkeää validointia.

Ennen muutoksen valmistumista tarkista runtime-käytös, resurssit, lokalisointi, persistence, lifecycle, input, audio ja asiaankuuluva desktop/mobile-paketointi.

## Laajuus ja tarkoitus

> **Planned documentation locale · v0.7.0**

Tämä kieli on valmisteltu tulevaa dokumentaatiota varten. LeoMiniGames v0.7.0 ei vielä ilmoita sitä nykyiseksi sovelluskieleksi.

This page exists so the wiki naming scheme and future translation workflow do not need to be redesigned later. Until application/runtime support is added and validated, use the current supported-language documentation or the canonical English technical reference.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Translation guide](Translation-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalisoitu sopimusyhteenveto

v0.7.0:ssa tuetut v0.5/v0.6 RCC -paketit pysyvät kelvollisina ilman `api_version`-kenttää; modernit paketit neuvottelevat `api_version`- ja `required_capabilities`-arvot. Uudet RCC-paketit käyttävät sisäistä `/`-prefiksiä ja host mounttaa ne polkuun `qrc:/mods/<id>/`; historiallinen `/mods/<id>`-rakenne hyväksytään vain, kun namespace pysyy kokonaan paketin sisällä. Ulkoinen QML suoritetaan erillisessä `QQmlEngine`-instanssissa game-scoped facadejen kautta; tämä vähentää oikeuksia mutta ei ole process sandbox. Pysyvä pelitila kuuluu `GameSave`en, asetukset `GameSettings`iin, ja Official/Verified/Native-L3 trust tulee auktoritatiivisesta YoungLion metadatasta, ei `manifest.json`ista. Audio ja haptics ovat valinnaisia capabilities ja niiden on epäonnistuttava turvallisesti.

## Julkaisu- ja QA-vaatimukset

Ennen julkaisua tarkista QML/resources, `save → disk → reload → restore`, background/foreground ja välitön sulkeminen tärkeän toiminnon jälkeen, runtime-kielen/teeman vaihto, placeholder parity, desktop mouse/keyboard ja mobile touch/safe-area, audio/haptics fallback, RCC namespace ja trust metadata. CI, staattiset validatorit, simulatorit ja cross-buildit ovat näyttöä, mutta eivät korvaa oikean laitteen QA:ta.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Käytännön työnkulku

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Tarkka v0.7.0-sopimus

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




## Yhteensopivuus ja virhetilanteet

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

## Julkaisun tarkistuslista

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

> API-nimet, manifest keys, tiedostomuodot ja trust semantics ovat kanonisia repository sourcessa. Ristiriidassa source contract pätee.

## Liittyvät sivut

[Home](FI-Home) · [Getting Started](FI-Getting-Started) · [User Guide](FI-User-Guide) · [Architecture](FI-Architecture) · [Content System](FI-Content-System) · [Developer Guide](FI-Developer-Guide) · [Package & SDK](FI-Package-SDK) · [Host Services](FI-Host-Services) · [Plugin Levels](FI-Plugin-Levels) · [Theme & Localization](FI-Theme-Localization) · [Localization](FI-Localization) · [Save & Lifecycle](FI-Save-Lifecycle) · [Save System](FI-Save-System) · [Publisher Trust & Security](FI-Trust-Security) · [Security Model](FI-Security-Model) · [Build & Troubleshooting](FI-Build-Troubleshooting) · [Testing & QA](FI-Testing-QA) · [Licensing & Publishing](FI-Licensing-Publishing) · [FAQ](FI-FAQ) · [Version 0.7.0](FI-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
