# Derleme ve Sorun Giderme — LeoMiniGames v0.7.0

> **Türkçe · v0.7.0 core documentation**

Derleme ve release belgeleri CI kapsamını gerçek cihaz doğrulamasından ayırır. Workflow platform artifactleri üretir; signing, notarization, lifecycle, audio, touch ve safe-area davranışı ayrıca test edilmelidir.

## v0.7.0 sözleşme sabitleri

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Kanonik teknik referanslar

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## İlgili temel sayfalar

- [Başlarken](TR-Getting-Started)
- [Güven ve Güvenlik](TR-Trust-Security)
- [v0.7.0](TR-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
