# Temas y localización — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

El host controla un tema activo y un flujo de localización. El contenido moderno usa alias semánticos y GameI18n para que los cambios de idioma y tema en runtime sean seguros.

## Puntos contractuales de v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Referencias técnicas canónicas

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Páginas principales relacionadas

- [Guía para desarrolladores](ES-Developer-Guide)
- [Guía de usuario](ES-User-Guide)
- [Guardado y ciclo de vida](ES-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
