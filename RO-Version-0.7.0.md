# Version 0.7.0 — Română — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Această pagină documentează în detaliu Version 0.7.0 pentru LeoMiniGames v0.7.0 și combină pași practici cu regulile exacte de runtime și pachete.

**Documentația este completă în această limbă, dar suportul lingvistic al aplicației este planificat și nu este declarat pentru v0.7.0.**

Principiul principal este păstrarea conținutului legacy suportat, iar conținutul nou să folosească scoped host services, capability negotiation și validare explicită.

Înainte ca o modificare să fie considerată completă, verificați comportamentul runtime, resursele, localizarea, persistence, lifecycle, input, audio și calea relevantă de packaging desktop/mobile.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Rezumat localizat al contractului

În v0.7.0, pachetele RCC v0.5/v0.6 suportate rămân valide chiar fără `api_version`; pachetele moderne negociază `api_version` și `required_capabilities`. RCC-urile noi folosesc prefixul intern `/` și sunt montate sub `qrc:/mods/<id>/`; layout-ul istoric `/mods/<id>` este acceptat doar dacă namespace-ul rămâne complet izolat în pachet. QML extern rulează într-un `QQmlEngine` separat cu facade limitate la joc; aceasta reduce privilegiile, dar nu este un process sandbox. Starea persistentă folosește `GameSave`, preferințele `GameSettings`, iar trust-ul Official/Verified/Native-L3 provine din metadata YoungLion autoritativă, nu din `manifest.json`. Audio și haptics sunt capabilities opționale și trebuie să eșueze în siguranță.

## Cerințe de release și QA

Înainte de publicare verificați QML/resources, `save → disk → reload → restore`, background/foreground și închiderea imediată după o operație importantă, schimbarea limbii/temei în runtime, placeholder parity, desktop mouse/keyboard și mobile touch/safe-area, fallback audio/haptics, RCC namespace și trust metadata. CI, validatoarele statice, simulatoarele și cross-build-urile sunt dovezi, dar nu înlocuiesc QA pe dispozitive reale.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flux de lucru practic

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Contract exact v0.7.0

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




## Compatibilitate și cazuri de eroare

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

## Listă de verificare pentru lansare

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

> Numele API, manifest keys, formatele de fișiere și trust semantics sunt canonice în repository source. În caz de conflict prevalează source contract.

## Pagini asociate

[Home](RO-Home) · [Getting Started](RO-Getting-Started) · [User Guide](RO-User-Guide) · [Architecture](RO-Architecture) · [Content System](RO-Content-System) · [Developer Guide](RO-Developer-Guide) · [Package & SDK](RO-Package-SDK) · [Host Services](RO-Host-Services) · [Plugin Levels](RO-Plugin-Levels) · [Theme & Localization](RO-Theme-Localization) · [Localization](RO-Localization) · [Save & Lifecycle](RO-Save-Lifecycle) · [Save System](RO-Save-System) · [Publisher Trust & Security](RO-Trust-Security) · [Security Model](RO-Security-Model) · [Build & Troubleshooting](RO-Build-Troubleshooting) · [Testing & QA](RO-Testing-QA) · [Licensing & Publishing](RO-Licensing-Publishing) · [FAQ](RO-FAQ) · [Version 0.7.0](RO-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
