# البناء واستكشاف الأخطاء — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

تفصل وثائق build/release بين تغطية CI والتحقق على الأجهزة الحقيقية. ما زالت signing وnotarization وlifecycle وaudio وtouch وsafe-area تحتاج QA خاصاً بالمنصة.

## مرتكزات عقد v0.7.0

- **Build system:** CMake + C++20 + Qt 6
- **Desktop:** qt-cmake / cmake
- **Android app id:** xyz.younglion.leominigames
- **Release builder:** .github/workflows/build-artifacts.yml (manual)
- **Windows:** portable ZIP + QtIFW EXE
- **Linux:** tar.gz + AppImage
- **macOS:** ZIP + DMG
- **Android:** APK/AAB lanes
- **CI is not hardware QA:** physical-device behavior must be verified separately

## المراجع التقنية المعتمدة

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

## الصفحات الأساسية المرتبطة

- [البدء](AR-Getting-Started)
- [الثقة والأمان](AR-Trust-Security)
- [v0.7.0](AR-Version-0.7.0)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
