# ビルドとトラブルシューティング — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

Build/release 文書は CI coverage と実機検証を分離します。Signing、notarization、lifecycle、audio、touch、safe-area は各プラットフォームで追加 QA が必要です。

## v0.7.0 契約アンカー

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## 正規の技術リファレンス

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## 関連コアページ

- [はじめに](JA-Getting-Started)
- [信頼とセキュリティ](JA-Trust-Security)
- [v0.7.0](JA-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
