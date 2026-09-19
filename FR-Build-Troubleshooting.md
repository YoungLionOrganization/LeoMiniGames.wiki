# Build et dépannage — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

La documentation build/release distingue couverture CI et validation réelle sur appareil. Signature, notarisation, lifecycle, audio, touch et safe areas nécessitent des tests de plateforme dédiés.

## Points contractuels v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Références techniques canoniques

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Pages principales associées

- [Bien démarrer](FR-Getting-Started)
- [Confiance et sécurité](FR-Trust-Security)
- [v0.7.0](FR-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
