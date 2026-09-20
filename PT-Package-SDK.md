# Pacotes e SDK — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Esta página documenta em detalhes Package & SDK no LeoMiniGames v0.7.0. Ela combina etapas práticas para usuários, desenvolvedores, publicadores e mantenedores com as regras exatas de runtime e pacote.

**Este idioma é suportado pelo aplicativo v0.7.0.**

A regra principal da v0.7.0 é preservar o conteúdo legado suportado enquanto novos conteúdos usam serviços do host com escopo, negociação de capacidades e validação explícita.

Antes de considerar uma alteração concluída, valide comportamento em runtime, recursos, localização, persistência, ciclo de vida, entrada, áudio e o caminho de empacotamento desktop/mobile relevante.

## Escopo e objetivo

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


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Resumo localizado do contrato

No v0.7.0, pacotes RCC v0.5/v0.6 suportados continuam válidos mesmo sem `api_version`; pacotes modernos negociam `api_version` e `required_capabilities`. Novos RCC usam o prefixo interno `/` e são montados em `qrc:/mods/<id>/`; o layout histórico `/mods/<id>` só é aceito quando o namespace permanece totalmente contido. QML externo roda em um `QQmlEngine` separado com facades limitadas ao jogo; isso reduz privilégios, mas não é sandbox de processo. Estado durável usa `GameSave`, preferências usam `GameSettings`, e confiança Official/Verified/Native-L3 vem de metadados autoritativos YoungLion, nunca de `manifest.json`. Áudio e haptics são capacidades opcionais e devem falhar de forma segura.

## Expectativas de publicação e QA

Antes de publicar, valide parsing QML e recursos, `save → disk → reload → restore`, background/foreground e fechamento imediato após ações importantes, troca de idioma/tema em runtime, paridade de placeholders, mouse/teclado no desktop e touch/safe-area no mobile, fallback de áudio/haptics, namespace RCC e metadados de confiança. CI, validadores estáticos, simuladores e cross-builds são evidências, mas não substituem QA em dispositivos reais.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Fluxo de trabalho prático

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## Contrato exato da v0.7.0

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

- The package format remains rcc-v1 for compatibility.
- Canonical internal RCC prefix is /; host mount becomes /mods/<id>.
- Legacy /mods/<id> prefixes are accepted only when fully namespace-contained.
- Modern fields include api_version, required_capabilities and optional save/settings/i18n metadata.
- schemas/plugin-manifest.schema.json is the machine-readable manifest schema.


### Runtime invariants

| Area | v0.7.0 invariant |
| --- | --- |
| Package compatibility | Supported v0.5/v0.6 RCC packages are not rejected merely for missing v0.7 metadata. |
| Modern package API | `api_version` / `required_capabilities` participate in negotiation; unknown hard requirements produce a readable incompatibility result. |
| RCC mount | Canonical internal prefix `/` is mounted below `qrc:/mods/<id>/`; legacy `/mods/<id>` is compatibility-only and namespace-contained. |
| External QML | Runs in a separate `QQmlEngine` with game-scoped service facades. This is privilege reduction, not a process sandbox. |
| Persistence | `GameSave` handles game state; `GameSettings` handles preferences; lifecycle background/close paths are durability boundaries. |
| Theme / i18n | Games should consume host theme/i18n services. Missing translations use deterministic fallback; theme changes should propagate through bindings. |
| Trust | `official`, `verified`, `native` or `plugin_level` values inside `manifest.json` cannot create authoritative trust. |
| Native/L3 | Separate reviewed path; not automatically allowed by license, manifest or source availability. |
| Optional hardware/backend | Audio/haptics capability failure must be non-fatal. |
| QA | Static validation and CI build success do not equal real-device verification. |


```text
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
sfx/

Runtime mount:
qrc:/mods/<id>/manifest.json
qrc:/mods/<id>/Main.qml
```

```bash
rcc -binary mod.qrc -o <id>-<version>.rcc
```


## Compatibilidade e casos de falha

- Never bake unrelated host namespaces such as /themes into a game RCC.
- Do not reinterpret legacy generic capabilities as hard v0.7 requirements.
- Do not treat plugin_level in the manifest as trust evidence.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Lista de verificação de lançamento

- [ ] v0.7.0 version scope is stated.
- [ ] Package/runtime identity and entry point are valid.
- [ ] QRC/RCC resources exist at the paths referenced by QML/manifest.
- [ ] User-visible strings use the localization system and placeholders are preserved.
- [ ] Persistent fields have both write and restore paths.
- [ ] Lifecycle/background/close persistence was exercised.
- [ ] Theme aliases and runtime theme switching were checked.
- [ ] Audio/haptics capability failure is safe.
- [ ] Mouse/keyboard and touch/mobile controls were reviewed where applicable.
- [ ] Publisher/trust claims come from authoritative metadata, not local manifest text.
- [ ] Static validator results are not presented as physical-device verification.

## Canonical repository references

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)
- [`mod-sdk/README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/mod-sdk/README.md)

> Nomes de API, chaves de manifesto, formatos de arquivo e semântica de confiança são canônicos no código-fonte do repositório. Em caso de conflito, prevalece o contrato fonte.

## Páginas relacionadas

[Home](PT-Home) · [Getting Started](PT-Getting-Started) · [User Guide](PT-User-Guide) · [Architecture](PT-Architecture) · [Content System](PT-Content-System) · [Developer Guide](PT-Developer-Guide) · [Package & SDK](PT-Package-SDK) · [Host Services](PT-Host-Services) · [Plugin Levels](PT-Plugin-Levels) · [Theme & Localization](PT-Theme-Localization) · [Localization](PT-Localization) · [Save & Lifecycle](PT-Save-Lifecycle) · [Save System](PT-Save-System) · [Publisher Trust & Security](PT-Trust-Security) · [Security Model](PT-Security-Model) · [Build & Troubleshooting](PT-Build-Troubleshooting) · [Testing & QA](PT-Testing-QA) · [Licensing & Publishing](PT-Licensing-Publishing) · [FAQ](PT-FAQ) · [Version 0.7.0](PT-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
