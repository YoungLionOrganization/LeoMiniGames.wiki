# Build i rozwiązywanie problemów — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Ta strona szczegółowo opisuje Build & Troubleshooting w LeoMiniGames v0.7.0. Łączy praktyczne kroki dla użytkowników, programistów, wydawców i opiekunów z dokładnymi regułami runtime i pakietów.

**Ten język jest obsługiwany przez aplikację v0.7.0.**

Główna zasada v0.7.0 to zachowanie wspieranej zawartości legacy przy jednoczesnym kierowaniu nowej zawartości do usług hosta o ograniczonym zakresie, negocjacji capabilities i jawnej walidacji.

Przed uznaniem zmiany za zakończoną należy sprawdzić zachowanie runtime, zasoby, lokalizację, trwałość danych, lifecycle, wejście, audio i odpowiednią ścieżkę pakowania desktop/mobile.

## Zakres i cel

> **Polski · v0.7.0 core documentation**

Dokumentacja build/release oddziela pokrycie CI od realnych testów urządzeń. Signing, notarization, lifecycle, audio, touch i safe-area wymagają dodatkowego QA.

## Kotwice kontraktu v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Kanoniczne referencje techniczne

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Powiązane strony główne

- [Pierwsze kroki](PL-Getting-Started)
- [Zaufanie i bezpieczeństwo](PL-Trust-Security)
- [v0.7.0](PL-Version-0.7.0)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Zlokalizowane podsumowanie kontraktu

W v0.7.0 obsługiwane pakiety RCC v0.5/v0.6 pozostają ważne bez `api_version`; nowoczesne pakiety negocjują `api_version` i `required_capabilities`. Nowe RCC używają wewnętrznego prefiksu `/` i są montowane pod `qrc:/mods/<id>/`; historyczny układ `/mods/<id>` jest akceptowany tylko wtedy, gdy namespace jest w pełni ograniczony do pakietu. Zewnętrzny QML działa w osobnym `QQmlEngine` z facade ograniczonymi do gry; redukuje to uprawnienia, ale nie jest sandboxem procesu. Trwały stan gry należy do `GameSave`, preferencje do `GameSettings`, a zaufanie Official/Verified/Native-L3 pochodzi z autorytatywnych metadanych YoungLion, nie z `manifest.json`. Audio i haptics są opcjonalne i muszą bezpiecznie się wyłączać.

## Oczekiwania dotyczące wydania i QA

Przed publikacją sprawdź parsowanie QML i zasoby, `save → disk → reload → restore`, background/foreground i natychmiastowe zamknięcie po ważnej akcji, zmianę języka/motywu w runtime, zgodność placeholderów, mysz/klawiaturę na desktopie oraz touch/safe-area na mobile, fallback audio/haptics, namespace RCC i metadane zaufania. CI, walidatory statyczne, symulatory i cross-buildy są dowodem, lecz nie zastępują QA na rzeczywistym urządzeniu.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktyczny przepływ pracy

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## Dokładny kontrakt v0.7.0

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


## Zgodność i przypadki błędów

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

## Lista kontrolna wydania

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

> Nazwy API, klucze manifestu, formaty plików i semantyka zaufania są kanoniczne w kodzie źródłowym repozytorium. W razie konfliktu obowiązuje kontrakt źródłowy.

## Powiązane strony

[Home](PL-Home) · [Getting Started](PL-Getting-Started) · [User Guide](PL-User-Guide) · [Architecture](PL-Architecture) · [Content System](PL-Content-System) · [Developer Guide](PL-Developer-Guide) · [Package & SDK](PL-Package-SDK) · [Host Services](PL-Host-Services) · [Plugin Levels](PL-Plugin-Levels) · [Theme & Localization](PL-Theme-Localization) · [Localization](PL-Localization) · [Save & Lifecycle](PL-Save-Lifecycle) · [Save System](PL-Save-System) · [Publisher Trust & Security](PL-Trust-Security) · [Security Model](PL-Security-Model) · [Build & Troubleshooting](PL-Build-Troubleshooting) · [Testing & QA](PL-Testing-QA) · [Licensing & Publishing](PL-Licensing-Publishing) · [FAQ](PL-FAQ) · [Version 0.7.0](PL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
