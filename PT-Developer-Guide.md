# Guia do desenvolvedor — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

Autores de jogos/mods devem reutilizar os serviços do host em vez de criar sistemas paralelos de save, tema, i18n, áudio ou lifecycle. Pacotes legacy continuam válidos e pacotes modernos podem declarar requisitos.

## Âncoras do contrato v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Referências técnicas canônicas

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Páginas principais relacionadas

- [Pacotes e SDK](PT-Package-SDK)
- [Temas e localização](PT-Theme-Localization)
- [Salvamento e ciclo de vida](PT-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
