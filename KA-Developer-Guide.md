# Developer Guide — ქართული — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

ეს გვერდი დეტალურად აღწერს Developer Guide-ს LeoMiniGames v0.7.0-ში და აერთიანებს პრაქტიკულ ნაბიჯებს ზუსტ runtime და package წესებთან.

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

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## ზუსტი v0.7.0 კონტრაქტი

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


## თავსებადობა და შეცდომები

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> API სახელები, manifest keys, file formats და trust semantics კანონიკურია repository source-ში. წინააღმდეგობისას source contract არის მთავარი.

## დაკავშირებული გვერდები

[Home](KA-Home) · [Getting Started](KA-Getting-Started) · [User Guide](KA-User-Guide) · [Architecture](KA-Architecture) · [Content System](KA-Content-System) · [Developer Guide](KA-Developer-Guide) · [Package & SDK](KA-Package-SDK) · [Host Services](KA-Host-Services) · [Plugin Levels](KA-Plugin-Levels) · [Theme & Localization](KA-Theme-Localization) · [Localization](KA-Localization) · [Save & Lifecycle](KA-Save-Lifecycle) · [Save System](KA-Save-System) · [Publisher Trust & Security](KA-Trust-Security) · [Security Model](KA-Security-Model) · [Build & Troubleshooting](KA-Build-Troubleshooting) · [Testing & QA](KA-Testing-QA) · [Licensing & Publishing](KA-Licensing-Publishing) · [FAQ](KA-FAQ) · [Version 0.7.0](KA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
