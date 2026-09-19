# Build e risoluzione problemi — LeoMiniGames v0.7.0

> **Italiano · v0.7.0 core documentation**

La documentazione build/release distingue copertura CI e verifica reale sui dispositivi. Firma, notarizzazione, lifecycle, audio, touch e safe-area richiedono QA dedicato.

## Punti fermi del contratto v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Riferimenti tecnici canonici

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Pagine principali correlate

- [Per iniziare](IT-Getting-Started)
- [Fiducia e sicurezza](IT-Trust-Security)
- [v0.7.0](IT-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
