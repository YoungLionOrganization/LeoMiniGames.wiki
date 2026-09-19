# Build και αντιμετώπιση προβλημάτων — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Η τεκμηρίωση build/release διαχωρίζει CI coverage από πραγματικό device verification. Signing, notarization, lifecycle, audio, touch και safe-area χρειάζονται επιπλέον QA.

## Σταθερά σημεία v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Κανονικές τεχνικές αναφορές

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Σχετικές βασικές σελίδες

- [Ξεκινώντας](EL-Getting-Started)
- [Εμπιστοσύνη και ασφάλεια](EL-Trust-Security)
- [v0.7.0](EL-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
