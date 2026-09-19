# Build & Troubleshooting — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

Build and release documentation separates configured CI coverage from real-device verification. The release workflow produces platform artifacts for manual review; signing, notarization, lifecycle, audio and touch behavior still require appropriate platform QA.

## v0.7.0 contract anchors

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Canonical technical references

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Related core pages

- [Getting Started](EN-Getting-Started)
- [Trust & Security](EN-Trust-Security)
- [v0.7.0](EN-Version-0.7.0)
