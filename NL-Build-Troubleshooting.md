# Build en probleemoplossing — LeoMiniGames v0.7.0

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

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
