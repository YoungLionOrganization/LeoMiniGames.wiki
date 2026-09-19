<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Building-Releases -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Building and releases

## Host build requirements

- CMake 3.21+;
- C++20 compiler;
- Qt 6.5+;
- Core, Gui, Qml, Quick, QuickControls2, Network, Svg;
- Qt Multimedia optional;
- Ninja recommended where supported.

Local development can use Qt 6.11.x. CI may deliberately use a different supported Qt minor when public package availability is more reliable.

## Desktop build

```text
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

## v0.7.0 release artifact intent

The release workflow is designed to produce platform-specific archives/installers, including Windows portable/QtIFW, Linux archives/AppImage, macOS ZIP/DMG, Android APK/AAB lanes and iOS simulator test artifacts.

A CI matrix entry is not equivalent to physical-device verification.

## Android signing

Do not commit keystores. Release automation expects signing material through repository secrets/ephemeral runner files. Maintain signing-key continuity when platform update rules require the same key.

## Validation before release

Run static project, security, i18n, distribution and v0.7 validators, then Qt/CTest runtime checks. Confirm installer/archive contents actually contain the executable, Qt/runtime libraries and required resources.

## Version consistency

Source metadata, manifest/package version, installer metadata, artifact names, release notes and wiki version labels should agree.
