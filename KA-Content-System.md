# Content System — ქართული — LeoMiniGames v0.7.0

> **ქართული · LeoMiniGames v0.7.0 · documentation complete / app language planned**

ეს გვერდი დეტალურად აღწერს Content System-ს LeoMiniGames v0.7.0-ში და აერთიანებს პრაქტიკულ ნაბიჯებს ზუსტ runtime და package წესებთან.

**დოკუმენტაცია ამ ენაზე სრულად არის მომზადებული, თუმცა აპლიკაციის ენობრივი მხარდაჭერა დაგეგმილია და v0.7.0-ში მხარდაჭერილად არ ითვლება.**

მთავარი პრინციპია მხარდაჭერილი legacy კონტენტის შენარჩუნება და ახალი კონტენტის scoped host services, capability negotiation და მკაფიო validation-ზე გადაყვანა.

ცვლილების დასრულებამდე უნდა შემოწმდეს runtime ქცევა, რესურსები, localization, persistence, lifecycle, input, audio და შესაბამისი desktop/mobile packaging.

## მოცულობა და მიზანი

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

<!-- LMG-WIKI-EXPANDED-V3 -->

## პრაქტიკული სამუშაო პროცესი

1. Choose the lowest privilege content type that can implement the game.
2. Use RCC Level 1/2 for normal Qt Quick content.
3. Use host services instead of duplicating theme/save/i18n systems.
4. Request Native/L3 only when native libraries or heavy native simulation are actually required.
5. Package, validate, test and publish through the appropriate trust path.

## ზუსტი v0.7.0 კონტრაქტი

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

- Built-in games are host-shipped compiled plugins.
- RCC games/mods are the preferred downloadable sandboxed content format.
- Themes are data-only RCC packages under /theme and must not execute QML/JS/native code.
- Developer RCCs are local/session-only and cannot self-escalate trust.
- Native/L3 is separately reviewed and policy-controlled.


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




## თავსებადობა და შეცდომები

- Plugin level is a trust/capability boundary, not a quality score.
- A theme must not modify gameplay rules.
- A manifest can request capabilities but cannot mint Official/Verified/Native status.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## რელიზის შემოწმების სია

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
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)
- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)

> API სახელები, manifest keys, file formats და trust semantics კანონიკურია repository source-ში. წინააღმდეგობისას source contract არის მთავარი.

## დაკავშირებული გვერდები

[Home](KA-Home) · [Getting Started](KA-Getting-Started) · [User Guide](KA-User-Guide) · [Architecture](KA-Architecture) · [Content System](KA-Content-System) · [Developer Guide](KA-Developer-Guide) · [Package & SDK](KA-Package-SDK) · [Host Services](KA-Host-Services) · [Plugin Levels](KA-Plugin-Levels) · [Theme & Localization](KA-Theme-Localization) · [Localization](KA-Localization) · [Save & Lifecycle](KA-Save-Lifecycle) · [Save System](KA-Save-System) · [Publisher Trust & Security](KA-Trust-Security) · [Security Model](KA-Security-Model) · [Build & Troubleshooting](KA-Build-Troubleshooting) · [Testing & QA](KA-Testing-QA) · [Licensing & Publishing](KA-Licensing-Publishing) · [FAQ](KA-FAQ) · [Version 0.7.0](KA-Version-0.7.0)
