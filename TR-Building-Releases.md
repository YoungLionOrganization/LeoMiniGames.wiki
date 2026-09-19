<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Building-Releases -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Build ve release

Host için CMake 3.21+, C++20 ve Qt 6.5+ gerekir. Qt Core, Gui, Qml, Quick, QuickControls2, Network ve Svg temel modüllerdir; Multimedia opsiyoneldir.

Desktop örneği:

```text
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

v0.7.0 release hedefleri Windows portable + QtIFW, Linux archive/AppImage, macOS ZIP/DMG, Android APK/AAB ve iOS simulator test paketlerini kapsar.

CI build’i fiziksel cihaz doğrulaması değildir.

Android keystore repo’ya commit edilmemeli; secret olarak tutulmalı ve runner’da geçici dosyaya açılmalıdır.

Release öncesi source/project/security/i18n/distribution/v0.7 validator’larını ve CTest’i çalıştır. Installer/ZIP içeriğinde executable, runtime library ve resource’ların gerçekten bulunduğunu doğrula.
