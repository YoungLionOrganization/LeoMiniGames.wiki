# Build i rozwiązywanie problemów — LeoMiniGames v0.7.0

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

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
