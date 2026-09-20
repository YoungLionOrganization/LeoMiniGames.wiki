# 빌드 및 문제 해결 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

이 페이지는 LeoMiniGames v0.7.0의 Build & Troubleshooting을 자세히 설명합니다. 사용자, 개발자, 퍼블리셔, 유지보수자를 위한 실전 단계와 정확한 runtime/패키지 규칙을 함께 제공합니다.

**이 언어는 v0.7.0 애플리케이션에서 지원됩니다.**

v0.7.0의 핵심 원칙은 지원되는 legacy 콘텐츠를 깨뜨리지 않으면서 새 콘텐츠에서 scoped host services, capability negotiation, 명시적 검증을 사용하는 것입니다.

변경을 완료하기 전에 runtime 동작, resources, localization, persistence, lifecycle, input, audio 및 관련 desktop/mobile packaging 경로를 검증해야 합니다.

## 범위와 목적

> **한국어 · v0.7.0 core documentation**

Build/release 문서는 CI coverage와 실제 장치 검증을 구분합니다. Signing, notarization, lifecycle, audio, touch, safe-area는 플랫폼별 추가 QA가 필요합니다.

## v0.7.0 계약 기준

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## 정식 기술 레퍼런스

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## 관련 핵심 페이지

- [시작하기](KO-Getting-Started)
- [신뢰 및 보안](KO-Trust-Security)
- [v0.7.0](KO-Version-0.7.0)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## 현지화된 계약 요약

v0.7.0에서 지원되는 v0.5/v0.6 RCC 패키지는 `api_version`이 없어도 유효하며, modern 패키지는 `api_version`과 `required_capabilities`를 협상합니다. 새 RCC는 내부 prefix `/`를 사용하고 host가 `qrc:/mods/<id>/` 아래에 mount합니다. 역사적인 `/mods/<id>` layout은 namespace가 패키지 내부에 완전히 제한될 때만 호환 경로로 허용됩니다. 외부 QML은 별도의 `QQmlEngine`과 game-scoped facade에서 실행되어 권한을 줄이지만 process sandbox는 아닙니다. 영구 game state는 `GameSave`, preferences는 `GameSettings`를 사용합니다. Official/Verified/Native-L3 trust는 `manifest.json`으로 만들 수 없으며 권위 있는 YoungLion metadata에서 와야 합니다. Audio와 haptics는 optional capability이며 실패 시 안전하게 비활성화되어야 합니다.

## 릴리스 및 QA 요구사항

배포 전 QML parsing/resource, `save → disk → reload → restore`, background/foreground 및 중요한 작업 직후 종료, runtime 언어/테마 변경, placeholder parity, desktop mouse/keyboard와 mobile touch/safe-area, audio/haptics fallback, RCC namespace와 trust metadata를 검증해야 합니다. CI, static validator, simulator, cross-build는 증거이지만 실제 기기 QA를 대체하지 않습니다.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## 실전 작업 흐름

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## 정확한 v0.7.0 계약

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


## 호환성과 실패 사례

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

## 릴리스 체크리스트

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

> API 이름, manifest key, file format, trust semantics의 정규 정의는 repository source입니다. 번역과 source가 충돌하면 source contract가 우선합니다.

## 관련 페이지

[Home](KO-Home) · [Getting Started](KO-Getting-Started) · [User Guide](KO-User-Guide) · [Architecture](KO-Architecture) · [Content System](KO-Content-System) · [Developer Guide](KO-Developer-Guide) · [Package & SDK](KO-Package-SDK) · [Host Services](KO-Host-Services) · [Plugin Levels](KO-Plugin-Levels) · [Theme & Localization](KO-Theme-Localization) · [Localization](KO-Localization) · [Save & Lifecycle](KO-Save-Lifecycle) · [Save System](KO-Save-System) · [Publisher Trust & Security](KO-Trust-Security) · [Security Model](KO-Security-Model) · [Build & Troubleshooting](KO-Build-Troubleshooting) · [Testing & QA](KO-Testing-QA) · [Licensing & Publishing](KO-Licensing-Publishing) · [FAQ](KO-FAQ) · [Version 0.7.0](KO-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
