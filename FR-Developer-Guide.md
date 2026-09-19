# Guide développeur — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

Les auteurs de jeux/mods doivent réutiliser les services host au lieu de créer des systèmes parallèles de sauvegarde, thème, i18n, audio ou lifecycle. Les paquets legacy restent valides et les paquets modernes peuvent déclarer leurs exigences.

## Points contractuels v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Références techniques canoniques

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Pages principales associées

- [Paquets et SDK](FR-Package-SDK)
- [Thèmes et localisation](FR-Theme-Localization)
- [Sauvegarde et cycle de vie](FR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
