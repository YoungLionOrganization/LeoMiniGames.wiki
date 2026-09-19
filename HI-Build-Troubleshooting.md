# बिल्ड और समस्या समाधान — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

Build/release docs CI coverage को real-device verification से अलग रखते हैं। Signing, notarization, lifecycle, audio, touch और safe-area के लिए platform QA जरूरी है।

## v0.7.0 अनुबंध आधार

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## कैनोनिकल तकनीकी संदर्भ

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## संबंधित मुख्य पेज

- [शुरुआत](HI-Getting-Started)
- [विश्वास और सुरक्षा](HI-Trust-Security)
- [v0.7.0](HI-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
