# Build och felsökning — LeoMiniGames v0.7.0

> **Svenska · LeoMiniGames v0.7.0 · runtime supported**

Den här sidan dokumenterar Build & Troubleshooting för LeoMiniGames v0.7.0 i detalj. Praktiska steg för användare, utvecklare, publicerare och underhållare kombineras med exakta runtime- och paketregler.

**Det här språket stöds av v0.7.0-applikationen.**

Huvudregeln i v0.7.0 är att bevara stödd legacy-innehåll samtidigt som nytt innehåll använder scoped host services, capability negotiation och tydlig validering.

Innan en ändring räknas som klar ska runtime-beteende, resurser, lokalisering, persistens, lifecycle, input, audio och relevant desktop/mobile-paketering verifieras.

## Omfattning och syfte

> **Svenska · v0.7.0 core documentation**

Build/release-dokumentation skiljer CI-täckning från verklig enhetstestning. Signing, notarization, lifecycle, audio, touch och safe-area kräver extra QA.

## v0.7.0-kontraktsankare

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Kanoniska tekniska referenser

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Relaterade kärnsidor

- [Kom igång](SV-Getting-Started)
- [Förtroende och säkerhet](SV-Trust-Security)
- [v0.7.0](SV-Version-0.7.0)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktiskt arbetsflöde

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Exakt v0.7.0-kontrakt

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


## Kompatibilitet och fel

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

## Releasechecklista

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

> API-namn, manifestnycklar, filformat och trust-semantik är kanoniska i repository-källan. Vid konflikt gäller källkontraktet.

## Relaterade sidor

[Home](SV-Home) · [Getting Started](SV-Getting-Started) · [User Guide](SV-User-Guide) · [Architecture](SV-Architecture) · [Content System](SV-Content-System) · [Developer Guide](SV-Developer-Guide) · [Package & SDK](SV-Package-SDK) · [Host Services](SV-Host-Services) · [Plugin Levels](SV-Plugin-Levels) · [Theme & Localization](SV-Theme-Localization) · [Localization](SV-Localization) · [Save & Lifecycle](SV-Save-Lifecycle) · [Save System](SV-Save-System) · [Publisher Trust & Security](SV-Trust-Security) · [Security Model](SV-Security-Model) · [Build & Troubleshooting](SV-Build-Troubleshooting) · [Testing & QA](SV-Testing-QA) · [Licensing & Publishing](SV-Licensing-Publishing) · [FAQ](SV-FAQ) · [Version 0.7.0](SV-Version-0.7.0)
