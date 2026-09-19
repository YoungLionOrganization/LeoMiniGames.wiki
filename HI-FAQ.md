# FAQ — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

यह FAQ v0.7.0 में compatibility, save, theme, trust, audio, package और validation से जुड़े सामान्य प्रश्नों का उत्तर देता है।

## v0.7.0 अनुबंध आधार

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## कैनोनिकल तकनीकी संदर्भ

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## संबंधित मुख्य पेज

- [उपयोगकर्ता गाइड](HI-User-Guide)
- [डेवलपर गाइड](HI-Developer-Guide)
- [बिल्ड और समस्या समाधान](HI-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
