# Version 0.7.0 — ქართული — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

ეს გვერდი დეტალურად აღწერს Version 0.7.0-ს LeoMiniGames v0.7.0-ში და აერთიანებს პრაქტიკულ ნაბიჯებს ზუსტ runtime და package წესებთან.

**დოკუმენტაცია ამ ენაზე სრულად არის მომზადებული, თუმცა აპლიკაციის ენობრივი მხარდაჭერა დაგეგმილია და v0.7.0-ში მხარდაჭერილად არ ითვლება.**

მთავარი პრინციპია მხარდაჭერილი legacy კონტენტის შენარჩუნება და ახალი კონტენტის scoped host services, capability negotiation და მკაფიო validation-ზე გადაყვანა.

ცვლილების დასრულებამდე უნდა შემოწმდეს runtime ქცევა, რესურსები, localization, persistence, lifecycle, input, audio და შესაბამისი desktop/mobile packaging.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## ლოკალიზებული კონტრაქტის შეჯამება

v0.7.0-ში მხარდაჭერილი v0.5/v0.6 RCC პაკეტები ძალაში რჩება `api_version`-ის გარეშეც; თანამედროვე პაკეტები `api_version` და `required_capabilities` მნიშვნელობებს ათანხმებენ. ახალი RCC იყენებს შიდა `/` prefix-ს და host მას `qrc:/mods/<id>/` ქვეშ mount-ს უკეთებს; ისტორიული `/mods/<id>` განლაგება მიიღება მხოლოდ მაშინ, როცა namespace სრულად პაკეტშია მოქცეული. გარე QML ცალკე `QQmlEngine`-ში game-scoped facade-ებით მუშაობს; ეს უფლებებს ამცირებს, მაგრამ process sandbox არ არის. მუდმივი game state ინახება `GameSave`-ში, preferences — `GameSettings`-ში, ხოლო Official/Verified/Native-L3 trust მოდის ავტორიტეტული YoungLion metadata-დან და არა `manifest.json`-იდან. Audio და haptics optional capability-ებია და შეცდომისას უსაფრთხოდ უნდა გაითიშოს.

## რელიზისა და QA-ის მოთხოვნები

გამოქვეყნებამდე შეამოწმეთ QML/resources, `save → disk → reload → restore`, background/foreground და მნიშვნელოვანი ოპერაციის შემდეგ დაუყოვნებლივი დახურვა, runtime ენის/თემის შეცვლა, placeholder parity, desktop mouse/keyboard და mobile touch/safe-area, audio/haptics fallback, RCC namespace და trust metadata. CI, static validator, simulator და cross-build მტკიცებულებაა, მაგრამ რეალურ მოწყობილობაზე QA-ს ვერ ცვლის.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## პრაქტიკული სამუშაო პროცესი

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## ზუსტი v0.7.0 კონტრაქტი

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




## თავსებადობა და შეცდომები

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API სახელები, manifest keys, file formats და trust semantics კანონიკურია repository source-ში. წინააღმდეგობისას source contract არის მთავარი.

## დაკავშირებული გვერდები

[Home](KA-Home) · [Getting Started](KA-Getting-Started) · [User Guide](KA-User-Guide) · [Architecture](KA-Architecture) · [Content System](KA-Content-System) · [Developer Guide](KA-Developer-Guide) · [Package & SDK](KA-Package-SDK) · [Host Services](KA-Host-Services) · [Plugin Levels](KA-Plugin-Levels) · [Theme & Localization](KA-Theme-Localization) · [Localization](KA-Localization) · [Save & Lifecycle](KA-Save-Lifecycle) · [Save System](KA-Save-System) · [Publisher Trust & Security](KA-Trust-Security) · [Security Model](KA-Security-Model) · [Build & Troubleshooting](KA-Build-Troubleshooting) · [Testing & QA](KA-Testing-QA) · [Licensing & Publishing](KA-Licensing-Publishing) · [FAQ](KA-FAQ) · [Version 0.7.0](KA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
