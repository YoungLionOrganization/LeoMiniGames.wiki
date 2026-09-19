<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Getting-Started -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Getting started

## For players

Install an official build for your platform, launch LeoMiniGames, then choose a built-in or installed title from the Library. Built-ins are available offline. Catalog content can be downloaded when networking/catalog access is available.

v0.7.0 targets Windows, Linux, Android, iOS and macOS. Availability of a particular installer does not mean every physical device has been verified; the project keeps CI/build coverage separate from hardware QA.

## First-run checklist

1. Open **Settings** and verify language, sound and animation preferences.
2. Open the Library and run one built-in title.
3. If you use catalog packages, refresh the catalog and install a reviewed package.
4. If audio is unavailable, gameplay should continue without crashing; Qt Multimedia is optional.
5. On mobile, prefer touch/swipe controls exposed by the game; on desktop use mouse/keyboard controls.

## For developers

You need CMake 3.21+, a C++20 toolchain and Qt 6.5+ for the host. For RCC-only game development you mainly need Qt's `rcc` plus QML/JavaScript resources.

Read [Developer Guide](EN-Developer-Guide) before copying private application QML. External packages should use the public context services and must not import the private `LeoMiniGames` QML module.

## Your first modern RCC package

Typical source layout:

```text
my_game/
  manifest.json
  Main.qml
  assets/
  i18n/
  mod.qrc
```

Build the RCC with Qt `rcc`, then use Developer Lab for validation and a session-only mount. New packages should use RCC internal prefix `/`; the host mounts them under `qrc:/mods/<id>/`.

Next: [RCC Package Format](EN-RCC-Package-Format).
