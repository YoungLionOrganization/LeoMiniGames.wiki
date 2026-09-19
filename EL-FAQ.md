# FAQ — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Το FAQ καλύπτει συχνές ερωτήσεις για compatibility, saves, themes, trust, audio, packages και validation στο v0.7.0.

## Σταθερά σημεία v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Κανονικές τεχνικές αναφορές

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Σχετικές βασικές σελίδες

- [Οδηγός χρήστη](EL-User-Guide)
- [Οδηγός προγραμματιστή](EL-Developer-Guide)
- [Build και αντιμετώπιση προβλημάτων](EL-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
