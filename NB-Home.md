# Norsk bokmål — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Denne siden dokumenterer Home for LeoMiniGames v0.7.0 i detalj og kombinerer praktiske trinn med nøyaktige runtime- og pakkeregler.

**Dokumentasjonen er komplett på dette språket, men språkstøtte i applikasjonen er planlagt og hevdes ikke for v0.7.0.**

Hovedregelen er å bevare støttet legacy-innhold samtidig som nytt innhold bruker scoped host services, capability negotiation og eksplisitt validering.

Før en endring regnes som ferdig, må runtime-adferd, ressurser, lokalisering, persistence, lifecycle, input, audio og relevant desktop/mobile-pakking valideres.

## Omfang og formål

> **Planned documentation locale · v0.7.0**

Dette språket er klargjort for fremtidig dokumentasjonsutvidelse. LeoMiniGames v0.7.0 oppgir det ennå ikke som et gjeldende app-locale.

This page exists so the wiki naming scheme and future translation workflow do not need to be redesigned later. Until application/runtime support is added and validated, use the current supported-language documentation or the canonical English technical reference.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Translation guide](Translation-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalisert kontraktsammendrag

I v0.7.0 forblir støttede v0.5/v0.6 RCC-pakker gyldige uten `api_version`; moderne pakker forhandler `api_version` og `required_capabilities`. Nye RCC-pakker bruker internt prefiks `/` og monteres under `qrc:/mods/<id>/`; det historiske oppsettet `/mods/<id>` godtas bare når namespace er helt avgrenset i pakken. Ekstern QML kjører i en separat `QQmlEngine` med game-scoped facades; dette reduserer privilegier, men er ikke en process sandbox. Varig spilltilstand hører til `GameSave`, innstillinger til `GameSettings`, og Official/Verified/Native-L3 trust kommer fra autoritative YoungLion metadata, ikke `manifest.json`. Audio og haptics er valgfrie capabilities og må kunne feile trygt.

## Krav til release og QA

Før publisering må QML/resources, `save → disk → reload → restore`, background/foreground og umiddelbar lukking etter viktige handlinger, runtime språk-/temabytte, placeholder parity, desktop mouse/keyboard og mobile touch/safe-area, audio/haptics fallback, RCC namespace og trust metadata verifiseres. CI, statiske validatorer, simulatorer og cross-build er bevis, men erstatter ikke QA på ekte enheter.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktisk arbeidsflyt

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Nøyaktig v0.7.0-kontrakt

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




## Kompatibilitet og feiltilfeller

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

## Sjekkliste for utgivelse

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

> API-navn, manifest keys, filformater og trust semantics er kanoniske i repository source. Ved konflikt gjelder source contract.

## Relaterte sider

[Home](NB-Home) · [Getting Started](NB-Getting-Started) · [User Guide](NB-User-Guide) · [Architecture](NB-Architecture) · [Content System](NB-Content-System) · [Developer Guide](NB-Developer-Guide) · [Package & SDK](NB-Package-SDK) · [Host Services](NB-Host-Services) · [Plugin Levels](NB-Plugin-Levels) · [Theme & Localization](NB-Theme-Localization) · [Localization](NB-Localization) · [Save & Lifecycle](NB-Save-Lifecycle) · [Save System](NB-Save-System) · [Publisher Trust & Security](NB-Trust-Security) · [Security Model](NB-Security-Model) · [Build & Troubleshooting](NB-Build-Troubleshooting) · [Testing & QA](NB-Testing-QA) · [Licensing & Publishing](NB-Licensing-Publishing) · [FAQ](NB-FAQ) · [Version 0.7.0](NB-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
