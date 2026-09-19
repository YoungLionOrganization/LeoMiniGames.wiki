# FAQ — LeoMiniGames v0.7.0

> **Українська · v0.7.0 core documentation**

FAQ охоплює часті питання щодо сумісності, saves, тем, trust, audio, пакетів і validation v0.7.0.

## Опорні контракти v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Канонічні технічні посилання

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Пов’язані основні сторінки

- [Посібник користувача](UK-User-Guide)
- [Посібник розробника](UK-Developer-Guide)
- [Збірка й усунення проблем](UK-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
