# Package & SDK — ქართული — LeoMiniGames v0.7.0

> **ქართული · LeoMiniGames v0.7.0 · documentation complete / app language planned**

ეს გვერდი დეტალურად აღწერს Package & SDK-ს LeoMiniGames v0.7.0-ში და აერთიანებს პრაქტიკულ ნაბიჯებს ზუსტ runtime და package წესებთან.

**დოკუმენტაცია ამ ენაზე სრულად არის მომზადებული, თუმცა აპლიკაციის ენობრივი მხარდაჭერა დაგეგმილია და v0.7.0-ში მხარდაჭერილად არ ითვლება.**

მთავარი პრინციპია მხარდაჭერილი legacy კონტენტის შენარჩუნება და ახალი კონტენტის scoped host services, capability negotiation და მკაფიო validation-ზე გადაყვანა.

ცვლილების დასრულებამდე უნდა შემოწმდეს runtime ქცევა, რესურსები, localization, persistence, lifecycle, input, audio და შესაბამისი desktop/mobile packaging.

## მოცულობა და მიზანი

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

<!-- LMG-WIKI-EXPANDED-V3 -->

## პრაქტიკული სამუშაო პროცესი

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## ზუსტი v0.7.0 კონტრაქტი

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

- The package format remains rcc-v1 for compatibility.
- Canonical internal RCC prefix is /; host mount becomes /mods/<id>.
- Legacy /mods/<id> prefixes are accepted only when fully namespace-contained.
- Modern fields include api_version, required_capabilities and optional save/settings/i18n metadata.
- schemas/plugin-manifest.schema.json is the machine-readable manifest schema.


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


```text
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
sfx/

Runtime mount:
qrc:/mods/<id>/manifest.json
qrc:/mods/<id>/Main.qml
```

```bash
rcc -binary mod.qrc -o <id>-<version>.rcc
```


## თავსებადობა და შეცდომები

- Never bake unrelated host namespaces such as /themes into a game RCC.
- Do not reinterpret legacy generic capabilities as hard v0.7 requirements.
- Do not treat plugin_level in the manifest as trust evidence.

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

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)
- [`mod-sdk/README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/mod-sdk/README.md)

> API სახელები, manifest keys, file formats და trust semantics კანონიკურია repository source-ში. წინააღმდეგობისას source contract არის მთავარი.

## დაკავშირებული გვერდები

[Home](KA-Home) · [Getting Started](KA-Getting-Started) · [User Guide](KA-User-Guide) · [Architecture](KA-Architecture) · [Content System](KA-Content-System) · [Developer Guide](KA-Developer-Guide) · [Package & SDK](KA-Package-SDK) · [Host Services](KA-Host-Services) · [Plugin Levels](KA-Plugin-Levels) · [Theme & Localization](KA-Theme-Localization) · [Localization](KA-Localization) · [Save & Lifecycle](KA-Save-Lifecycle) · [Save System](KA-Save-System) · [Publisher Trust & Security](KA-Trust-Security) · [Security Model](KA-Security-Model) · [Build & Troubleshooting](KA-Build-Troubleshooting) · [Testing & QA](KA-Testing-QA) · [Licensing & Publishing](KA-Licensing-Publishing) · [FAQ](KA-FAQ) · [Version 0.7.0](KA-Version-0.7.0)
