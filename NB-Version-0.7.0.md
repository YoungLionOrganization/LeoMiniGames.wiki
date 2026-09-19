# Version 0.7.0 — Norsk bokmål — LeoMiniGames v0.7.0

> **Norsk bokmål · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Denne siden dokumenterer Version 0.7.0 for LeoMiniGames v0.7.0 i detalj og kombinerer praktiske trinn med nøyaktige runtime- og pakkeregler.

**Dokumentasjonen er komplett på dette språket, men språkstøtte i applikasjonen er planlagt og hevdes ikke for v0.7.0.**

Hovedregelen er å bevare støttet legacy-innhold samtidig som nytt innhold bruker scoped host services, capability negotiation og eksplisitt validering.

Før en endring regnes som ferdig, må runtime-adferd, ressurser, lokalisering, persistence, lifecycle, input, audio og relevant desktop/mobile-pakking valideres.

## Omfang og formål

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktisk arbeidsflyt

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Nøyaktig v0.7.0-kontrakt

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




## Kompatibilitet og feiltilfeller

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API-navn, manifest keys, filformater og trust semantics er kanoniske i repository source. Ved konflikt gjelder source contract.

## Relaterte sider

[Home](NB-Home) · [Getting Started](NB-Getting-Started) · [User Guide](NB-User-Guide) · [Architecture](NB-Architecture) · [Content System](NB-Content-System) · [Developer Guide](NB-Developer-Guide) · [Package & SDK](NB-Package-SDK) · [Host Services](NB-Host-Services) · [Plugin Levels](NB-Plugin-Levels) · [Theme & Localization](NB-Theme-Localization) · [Localization](NB-Localization) · [Save & Lifecycle](NB-Save-Lifecycle) · [Save System](NB-Save-System) · [Publisher Trust & Security](NB-Trust-Security) · [Security Model](NB-Security-Model) · [Build & Troubleshooting](NB-Build-Troubleshooting) · [Testing & QA](NB-Testing-QA) · [Licensing & Publishing](NB-Licensing-Publishing) · [FAQ](NB-FAQ) · [Version 0.7.0](NB-Version-0.7.0)
