# Build en probleemoplossing — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Deze pagina documenteert Build & Troubleshooting voor LeoMiniGames v0.7.0 in detail. Praktische stappen voor gebruikers, ontwikkelaars, publishers en maintainers worden gecombineerd met de exacte runtime- en pakketregels.

**Deze taal wordt ondersteund door de v0.7.0-applicatie.**

De hoofdregel in v0.7.0 is ondersteunde legacy-inhoud behouden terwijl nieuwe inhoud scoped host services, capability negotiation en expliciete validatie gebruikt.

Voordat een wijziging klaar is, moeten runtimegedrag, resources, lokalisatie, persistentie, lifecycle, input, audio en het relevante desktop/mobile-pakketpad worden gevalideerd.

## Reikwijdte en doel

> **Nederlands · v0.7.0 core documentation**

Build/release-documentatie scheidt CI-dekking van echte apparaattests. Signing, notarization, lifecycle, audio, touch en safe-area vereisen extra platform-QA.

## v0.7.0-contractankers

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Canonieke technische referenties

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Gerelateerde kernpagina’s

- [Aan de slag](NL-Getting-Started)
- [Vertrouwen en beveiliging](NL-Trust-Security)
- [v0.7.0](NL-Version-0.7.0)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Gelokaliseerde contractsamenvatting

In v0.7.0 blijven ondersteunde v0.5/v0.6-RCC-pakketten geldig wanneer `api_version` ontbreekt; moderne pakketten onderhandelen over `api_version` en `required_capabilities`. Nieuwe RCC’s gebruiken intern prefix `/` en worden gemount onder `qrc:/mods/<id>/`; de historische indeling `/mods/<id>` wordt alleen geaccepteerd als de namespace volledig begrensd blijft. Externe QML draait in een aparte `QQmlEngine` met game-scoped facades; dit vermindert privileges maar is geen process-sandbox. Duurzame spelstatus hoort in `GameSave`, voorkeuren in `GameSettings`, en Official/Verified/Native-L3-trust komt uit autoritatieve YoungLion-metadata, niet uit `manifest.json`. Audio en haptics zijn optionele capabilities en moeten veilig kunnen uitvallen.

## Release- en QA-verwachtingen

Controleer vóór publicatie QML-parsing en resources, `save → disk → reload → restore`, background/foreground en direct sluiten na belangrijke acties, runtime taal/thema-wijzigingen, placeholder-pariteit, desktop muis/toetsenbord en mobiele touch/safe-area-paden, audio/haptics-fallback, RCC-namespace en trustmetadata. CI, statische validators, simulators en cross-builds leveren bewijs, maar vervangen geen QA op echte apparaten.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktische workflow

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Exact v0.7.0-contract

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


## Compatibiliteit en foutgevallen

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

## Releasechecklist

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

> API-namen, manifestsleutels, bestandsformaten en trust-semantiek zijn canoniek in de repositorybron. Bij conflict geldt het broncontract.

## Gerelateerde pagina’s

[Home](NL-Home) · [Getting Started](NL-Getting-Started) · [User Guide](NL-User-Guide) · [Architecture](NL-Architecture) · [Content System](NL-Content-System) · [Developer Guide](NL-Developer-Guide) · [Package & SDK](NL-Package-SDK) · [Host Services](NL-Host-Services) · [Plugin Levels](NL-Plugin-Levels) · [Theme & Localization](NL-Theme-Localization) · [Localization](NL-Localization) · [Save & Lifecycle](NL-Save-Lifecycle) · [Save System](NL-Save-System) · [Publisher Trust & Security](NL-Trust-Security) · [Security Model](NL-Security-Model) · [Build & Troubleshooting](NL-Build-Troubleshooting) · [Testing & QA](NL-Testing-QA) · [Licensing & Publishing](NL-Licensing-Publishing) · [FAQ](NL-FAQ) · [Version 0.7.0](NL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
