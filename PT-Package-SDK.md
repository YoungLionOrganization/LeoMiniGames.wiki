# Pacotes e SDK — LeoMiniGames v0.7.0

> **Português · v0.7.0 core documentation**

Jogos e mods baixáveis continuam usando rcc-v1. Pacotes modernos usam o prefixo canônico e metadados opcionais de v0.7; o manifest não pode conceder a si próprio confiança, verificação ou Native/L3.

## Âncoras do contrato v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Referências técnicas canônicas

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Páginas principais relacionadas

- [Guia do desenvolvedor](PT-Developer-Guide)
- [Arquitetura](PT-Architecture)
- [Confiança e segurança](PT-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
