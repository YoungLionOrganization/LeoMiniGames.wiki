# Build và khắc phục sự cố — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Tài liệu build/release tách phạm vi CI khỏi kiểm thử thiết bị thực. Signing, notarization, lifecycle, audio, touch và safe-area cần QA nền tảng riêng.

## Mốc hợp đồng v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## Tham chiếu kỹ thuật chuẩn

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## Trang cốt lõi liên quan

- [Bắt đầu](VI-Getting-Started)
- [Tin cậy và bảo mật](VI-Trust-Security)
- [v0.7.0](VI-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
