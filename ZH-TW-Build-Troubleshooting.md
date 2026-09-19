# 建置與疑難排解 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

Build/release 文件將 CI coverage 與真實裝置驗證分開。Signing、notarization、lifecycle、audio、touch 與 safe-area 仍需要平台 QA。

## v0.7.0 契約錨點

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## 權威技術參考

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## 相關核心頁面

- [快速開始](ZH-TW-Getting-Started)
- [信任與安全](ZH-TW-Trust-Security)
- [v0.7.0](ZH-TW-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
