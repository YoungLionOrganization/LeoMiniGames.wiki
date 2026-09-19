# Build & Fehlerbehebung — LeoMiniGames v0.7.0

> **Deutsch · v0.7.0 core documentation**

Build- und Release-Dokumentation trennt CI-Abdeckung von echter Geräteprüfung. Signierung, Notarisierung, Lifecycle, Audio, Touch und Safe-Area-Verhalten müssen zusätzlich auf passenden Plattformen geprüft werden.

## v0.7.0-Vertragsanker

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Kanonische technische Referenzen

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Verwandte Kernseiten

- [Erste Schritte](DE-Getting-Started)
- [Vertrauen & Sicherheit](DE-Trust-Security)
- [v0.7.0](DE-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
