# Build & Troubleshooting — اردو — LeoMiniGames v0.7.0

> **اردو · LeoMiniGames v0.7.0 · documentation complete / app language planned**

یہ صفحہ LeoMiniGames v0.7.0 کے لیے Build & Troubleshooting کو تفصیل سے دستاویزی شکل دیتا ہے اور عملی مراحل کو درست runtime اور package قواعد کے ساتھ جوڑتا ہے۔

**اس زبان میں دستاویزات مکمل ہیں، لیکن ایپ کی زبان کی معاونت منصوبہ بندی میں ہے اور v0.7.0 کے لیے معاون ہونے کا دعویٰ نہیں کیا جاتا۔**

بنیادی اصول یہ ہے کہ معاون legacy مواد کو برقرار رکھا جائے اور نئے مواد میں scoped host services، capability negotiation اور واضح validation استعمال کی جائے۔

تبدیلی کو مکمل سمجھنے سے پہلے runtime رویہ، resources، localization، persistence، lifecycle، input، audio اور متعلقہ desktop/mobile packaging راستے کی جانچ کریں۔

## دائرہ اور مقصد

CMake/Qt requirements, desktop/mobile packaging, common runtime failures, Android signing and the distinction between CI build success and real-device QA.

<!-- LMG-WIKI-EXPANDED-V3 -->

## عملی ورک فلو

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## درست v0.7.0 معاہدہ

CMake/Qt requirements, desktop/mobile packaging, common runtime failures, Android signing and the distinction between CI build success and real-device QA.

- Source floor is Qt 6.5+ with C++20 and CMake; local Qt 6.11.1 is supported.
- CI may use Qt 6.10.2 for online package reliability without redefining the source floor.
- Release targets include desktop archives/installers, Android APK/AAB and test-oriented Apple artifacts.
- Android signing secrets belong in GitHub Actions secrets, never the repository.
- Static validators do not replace a real Qt build or device test.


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


```bash
python3 tools/source_guard.py
python3 tools/validate_project.py
python3 tools/sanity_check.py
python3 tools/security_audit.py
python3 tools/validate_i18n.py
python3 tools/validate_distribution.py
python3 tools/audit_prebuilt_binaries.py
python3 tools/validate_v070.py
```


## مطابقت اور خرابی کی صورتیں

- Do not call unsigned macOS/iOS artifacts notarized/App-Store-ready.
- Do not assume Android external RCC audio works because desktop does.
- Do not ignore QML runtime warnings after a successful compile.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## ریلیز چیک لسٹ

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

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

> API نام، manifest keys، file formats اور trust semantics کے لیے repository source canonical ہے۔ اختلاف کی صورت میں source contract معتبر ہوگا۔

## متعلقہ صفحات

[Home](UR-Home) · [Getting Started](UR-Getting-Started) · [User Guide](UR-User-Guide) · [Architecture](UR-Architecture) · [Content System](UR-Content-System) · [Developer Guide](UR-Developer-Guide) · [Package & SDK](UR-Package-SDK) · [Host Services](UR-Host-Services) · [Plugin Levels](UR-Plugin-Levels) · [Theme & Localization](UR-Theme-Localization) · [Localization](UR-Localization) · [Save & Lifecycle](UR-Save-Lifecycle) · [Save System](UR-Save-System) · [Publisher Trust & Security](UR-Trust-Security) · [Security Model](UR-Security-Model) · [Build & Troubleshooting](UR-Build-Troubleshooting) · [Testing & QA](UR-Testing-QA) · [Licensing & Publishing](UR-Licensing-Publishing) · [FAQ](UR-FAQ) · [Version 0.7.0](UR-Version-0.7.0)
