# Build və problemlərin həlli — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

Build və release sənədləri CI əhatəsini real cihaz yoxlamasından ayırır. Workflow platform artefaktları yaradır; signing, notarization, lifecycle, audio, touch və safe-area davranışı ayrıca sınaqdan keçirilməlidir.

## v0.7.0 müqavilə dayaqları

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Kanonik texniki istinadlar

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Əlaqəli əsas səhifələr

- [Başlanğıc](AZ-Getting-Started)
- [Etibar və təhlükəsizlik](AZ-Trust-Security)
- [v0.7.0](AZ-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
