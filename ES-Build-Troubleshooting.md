# Compilación y solución de problemas — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

La documentación de build/release separa la cobertura de CI de las pruebas reales en dispositivos. Firma, notarización, lifecycle, audio, touch y safe areas requieren QA adicional.

## Puntos contractuales de v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Referencias técnicas canónicas

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Páginas principales relacionadas

- [Primeros pasos](ES-Getting-Started)
- [Confianza y seguridad](ES-Trust-Security)
- [v0.7.0](ES-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
