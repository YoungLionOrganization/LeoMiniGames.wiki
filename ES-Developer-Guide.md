# Guía para desarrolladores — LeoMiniGames v0.7.0

> **Español · v0.7.0 core documentation**

Los autores de juegos y mods deben reutilizar los servicios del host en vez de crear sistemas paralelos de guardado, tema, i18n, audio o ciclo de vida. Los paquetes legacy siguen siendo válidos y los modernos pueden declarar requisitos.

## Puntos contractuales de v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Referencias técnicas canónicas

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Páginas principales relacionadas

- [Paquetes y SDK](ES-Package-SDK)
- [Temas y localización](ES-Theme-Localization)
- [Guardado y ciclo de vida](ES-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
