# 빌드 및 문제 해결 — LeoMiniGames v0.7.0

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

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
