# FAQ — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

Cette FAQ traite les questions d’intégration les plus fréquentes concernant compatibilité, sauvegarde, thèmes, confiance, audio, paquets et validation.

## Points contractuels v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Références techniques canoniques

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Pages principales associées

- [Guide utilisateur](FR-User-Guide)
- [Guide développeur](FR-Developer-Guide)
- [Build et dépannage](FR-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
