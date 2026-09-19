# FAQ — LeoMiniGames v0.7.0

> **English · v0.7.0 core documentation**

This FAQ answers the compatibility, save, theme, trust, audio, package and validation questions that most often cause incorrect integrations in LeoMiniGames v0.7.0.

## v0.7.0 contract anchors

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Canonical technical references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Related core pages

- [User Guide](EN-User-Guide)
- [Developer Guide](EN-Developer-Guide)
- [Build & Troubleshooting](EN-Build-Troubleshooting)
