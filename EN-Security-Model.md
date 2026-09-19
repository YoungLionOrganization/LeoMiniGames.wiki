# Security Model — LeoMiniGames v0.7.0

LeoMiniGames treats external RCC QML/JavaScript as **untrusted application content**. The goal is privilege reduction and scoped integration while preserving supported legacy packages.

## External QML boundary

External packages are inspected before mount and execute in a separate `QQmlEngine` with game-scoped service facades. They do not receive raw application paths, package managers, unrestricted diagnostics export or arbitrary filesystem audio access.

A separate QML engine is a privilege-reduction boundary, **not a process sandbox**. Hostile QML can still consume process CPU or memory; true hostile-code containment requires a process/platform sandbox.

## RCC namespace

Modern packages use internal prefix `/` and are mounted at `/mods/<id>`. Historical RCCs that already embed `/mods/<id>` are accepted only when all resources remain contained in the package namespace. A legacy package cannot use compatibility mounting to inject host namespaces such as `/themes`.

## Publisher trust

Manifest fields such as `official`, `verified`, `reviewed`, `native` or `plugin_level` are not authoritative. YoungLion trust badges and Native/L3 permission come only from the trusted catalog/review boundary.

## Developer Mode

Developer RCC imports are session-oriented, scoped and collision-checked. Local manifests never receive Native/L3 authority; Developer-local network access is disabled in the current security boundary.

## Native/L3

Native extensions require reviewed trust metadata, compatible Qt/API metadata and exact integrity checks. Dynamic native plugin loading is disabled on Android and iOS in v0.7.0.

## Network, state and audio

Modern external games need the declared HTTPS/network capability for external network use. `GameSave`, stats and achievements use bounded storage. Qt Multimedia is capability-probed and audio failure is non-fatal.

## Source reference

See [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md) and [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md).
