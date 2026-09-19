# Temas e localização — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

O host controla um tema ativo e um fluxo de localização. Conteúdo moderno usa aliases semânticos e GameI18n para mudanças seguras de idioma/tema em runtime.

## Âncoras do contrato v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Referências técnicas canônicas

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Páginas principais relacionadas

- [Guia do desenvolvedor](PT-Developer-Guide)
- [Guia do usuário](PT-User-Guide)
- [Salvamento e ciclo de vida](PT-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
