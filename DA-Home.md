# Dansk — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Denne side dokumenterer Home for LeoMiniGames v0.7.0 i detaljer og kombinerer praktiske trin med de præcise runtime- og pakkeregler.

**Dokumentationen er komplet på dette sprog, men sprogunderstøttelse i applikationen er planlagt og hævdes ikke for v0.7.0.**

Hovedreglen er at bevare understøttet legacy-indhold og lade nyt indhold bruge scoped host services, capability negotiation og eksplicit validering.

Før en ændring er færdig, skal runtime-adfærd, ressourcer, lokalisering, persistence, lifecycle, input, audio og relevant desktop/mobile-pakning kontrolleres.

## Omfang og formål

> **Planned documentation locale · v0.7.0**

Dette sprog er klargjort til fremtidig dokumentation. LeoMiniGames v0.7.0 annoncerer det endnu ikke som et aktuelt app-locale.

This page exists so the wiki naming scheme and future translation workflow do not need to be redesigned later. Until application/runtime support is added and validated, use the current supported-language documentation or the canonical English technical reference.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Translation guide](Translation-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokaliseret kontraktoversigt

I v0.7.0 forbliver understøttede v0.5/v0.6 RCC-pakker gyldige uden `api_version`; moderne pakker forhandler `api_version` og `required_capabilities`. Nye RCC-pakker bruger internt prefix `/` og mountes under `qrc:/mods/<id>/`; det historiske layout `/mods/<id>` accepteres kun, når namespace er fuldt afgrænset i pakken. Ekstern QML kører i en separat `QQmlEngine` med game-scoped facades; det reducerer privilegier, men er ikke en process sandbox. Vedvarende spiltilstand hører til `GameSave`, præferencer til `GameSettings`, og Official/Verified/Native-L3 trust kommer fra autoritative YoungLion metadata, ikke `manifest.json`. Audio og haptics er valgfrie capabilities og skal kunne fejle sikkert.

## Krav til release og QA

Før publicering skal QML/resources, `save → disk → reload → restore`, background/foreground og øjeblikkelig lukning efter vigtige handlinger, runtime sprog-/temaskift, placeholder parity, desktop mouse/keyboard og mobile touch/safe-area, audio/haptics fallback, RCC namespace og trust metadata verificeres. CI, statiske validatorer, simulatorer og cross-builds er evidens, men erstatter ikke QA på rigtig hardware.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktisk arbejdsgang

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Præcis v0.7.0-kontrakt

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




## Kompatibilitet og fejltilfælde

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

## Udgivelsestjekliste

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

> API-navne, manifest keys, filformater og trust semantics er kanoniske i repository source. Ved konflikt gælder source contract.

## Relaterede sider

[Home](DA-Home) · [Getting Started](DA-Getting-Started) · [User Guide](DA-User-Guide) · [Architecture](DA-Architecture) · [Content System](DA-Content-System) · [Developer Guide](DA-Developer-Guide) · [Package & SDK](DA-Package-SDK) · [Host Services](DA-Host-Services) · [Plugin Levels](DA-Plugin-Levels) · [Theme & Localization](DA-Theme-Localization) · [Localization](DA-Localization) · [Save & Lifecycle](DA-Save-Lifecycle) · [Save System](DA-Save-System) · [Publisher Trust & Security](DA-Trust-Security) · [Security Model](DA-Security-Model) · [Build & Troubleshooting](DA-Build-Troubleshooting) · [Testing & QA](DA-Testing-QA) · [Licensing & Publishing](DA-Licensing-Publishing) · [FAQ](DA-FAQ) · [Version 0.7.0](DA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
