# ساخت و رفع اشکال — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

اسناد build/release پوشش CI را از تست واقعی دستگاه جدا می‌کنند. Signing، notarization، lifecycle، audio، touch و safe-area به QA پلتفرم نیاز دارند.

## نقاط ثابت قرارداد v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## مرجع فنی کانونی

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## صفحه‌های اصلی مرتبط

- [شروع کار](FA-Getting-Started)
- [اعتماد و امنیت](FA-Trust-Security)
- [v0.7.0](FA-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
