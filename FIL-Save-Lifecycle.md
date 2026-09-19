# Save & Lifecycle — Filipino — LeoMiniGames v0.7.0

> **Filipino · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Detalyadong dinodokumento ng pahinang ito ang Save & Lifecycle para sa LeoMiniGames v0.7.0 at pinagsasama ang praktikal na hakbang sa eksaktong runtime at package rules.

**Kumpleto ang dokumentasyon sa wikang ito, ngunit nakaplano pa ang language support ng application at hindi ito ipinapakitang suportado sa v0.7.0.**

Ang pangunahing prinsipyo ay panatilihin ang suportadong legacy content at gamitin sa bagong content ang scoped host services, capability negotiation, at malinaw na validation.

Bago ituring na kumpleto ang pagbabago, i-validate ang runtime behavior, resources, localization, persistence, lifecycle, input, audio, at kaugnay na desktop/mobile packaging path.

## Saklaw at layunin

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktikal na daloy ng trabaho

1. List every persistent field.
2. Write through GameSave and test disk reload.
3. Register migrations before loading older save versions.
4. Force save after important transactions and lifecycle boundaries.
5. For offline progress, compute with local variables then apply the result to UI once.

## Eksaktong kontrata ng v0.7.0

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

- Settings and gameplay state are intentionally separate domains.
- GameSave uses atomic primary writes and backup recovery.
- Background/close/quit are durability boundaries and use forced-save paths.
- Schema migrations must be explicit and ordered.
- Offline progression should calculate elapsed real time in batches rather than thousands of QML property updates.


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




## Compatibility at mga failure case

- A recent autosave optimization must not skip a just-completed transaction.
- Do not store nested mutable progress only in QSettings.
- Do not silently relabel an old save when a required migration is missing.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Release checklist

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

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Canonical sa repository source ang API names, manifest keys, file formats, at trust semantics. Kapag may conflict, source contract ang masusunod.

## Mga kaugnay na pahina

[Home](FIL-Home) · [Getting Started](FIL-Getting-Started) · [User Guide](FIL-User-Guide) · [Architecture](FIL-Architecture) · [Content System](FIL-Content-System) · [Developer Guide](FIL-Developer-Guide) · [Package & SDK](FIL-Package-SDK) · [Host Services](FIL-Host-Services) · [Plugin Levels](FIL-Plugin-Levels) · [Theme & Localization](FIL-Theme-Localization) · [Localization](FIL-Localization) · [Save & Lifecycle](FIL-Save-Lifecycle) · [Save System](FIL-Save-System) · [Publisher Trust & Security](FIL-Trust-Security) · [Security Model](FIL-Security-Model) · [Build & Troubleshooting](FIL-Build-Troubleshooting) · [Testing & QA](FIL-Testing-QA) · [Licensing & Publishing](FIL-Licensing-Publishing) · [FAQ](FIL-FAQ) · [Version 0.7.0](FIL-Version-0.7.0)
