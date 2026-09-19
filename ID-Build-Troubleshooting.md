# Build dan pemecahan masalah — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Dokumentasi build/release memisahkan cakupan CI dari pengujian perangkat nyata. Signing, notarization, lifecycle, audio, touch, dan safe-area membutuhkan QA platform tambahan.

## Jangkar kontrak v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Referensi teknis kanonis

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Halaman inti terkait

- [Memulai](ID-Getting-Started)
- [Kepercayaan dan keamanan](ID-Trust-Security)
- [v0.7.0](ID-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
