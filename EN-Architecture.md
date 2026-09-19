# Architecture — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

The v0.7.0 architecture separates the shell, Game Host, external QML runtime and scoped host services. Backward compatibility is implemented with adapters and package negotiation rather than restoring unrestricted host access.

## v0.7.0 contract anchors

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Canonical technical references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Related core pages

- [Developer Guide](EN-Developer-Guide)
- [Package & SDK](EN-Package-SDK)
- [Trust & Security](EN-Trust-Security)
