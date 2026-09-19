# Thèmes et localisation — LeoMiniGames v0.7.0

> **Français · v0.7.0 core documentation**

Le host possède un seul thème actif et un flux de localisation. Le contenu moderne utilise les alias sémantiques et GameI18n afin que les changements de langue/thème à l’exécution restent fiables.

## Points contractuels v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Références techniques canoniques

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Pages principales associées

- [Guide développeur](FR-Developer-Guide)
- [Guide utilisateur](FR-User-Guide)
- [Sauvegarde et cycle de vie](FR-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
