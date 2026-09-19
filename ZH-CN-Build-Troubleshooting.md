# 构建与故障排查 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

Build/release 文档将 CI coverage 与真实设备验证分开。Signing、notarization、lifecycle、audio、touch 和 safe-area 仍需对应平台 QA。

## v0.7.0 合约锚点

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## 权威技术参考

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## 相关核心页面

- [快速开始](ZH-CN-Getting-Started)
- [信任与安全](ZH-CN-Trust-Security)
- [v0.7.0](ZH-CN-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
