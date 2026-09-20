# Confiança e segurança — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Esta página documenta em detalhes Publisher Trust & Security no LeoMiniGames v0.7.0. Ela combina etapas práticas para usuários, desenvolvedores, publicadores e mantenedores com as regras exatas de runtime e pacote.

**Este idioma é suportado pelo aplicativo v0.7.0.**

A regra principal da v0.7.0 é preservar o conteúdo legado suportado enquanto novos conteúdos usam serviços do host com escopo, negociação de capacidades e validação explícita.

Antes de considerar uma alteração concluída, valide comportamento em runtime, recursos, localização, persistência, ciclo de vida, entrada, áudio e o caminho de empacotamento desktop/mobile relevante.

## Escopo e objetivo

> **Português · v0.7.0 core documentation**

Conteúdo RCC externo é tratado como não confiável até ser validado. O host valida namespaces, capabilities e confiança do publisher; Native/L3 permanece um caminho separado de maior confiança.

## Âncoras do contrato v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Referências técnicas canônicas

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Páginas principais relacionadas

- [Arquitetura](PT-Architecture)
- [Pacotes e SDK](PT-Package-SDK)
- [Build e solução de problemas](PT-Build-Troubleshooting)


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

1. Validate package structure and SHA-256.
2. Resolve publisher trust only from the canonical trusted boundary.
3. Create scoped services and external engine.
4. Deny undeclared modern network access.
5. Record diagnostics without leaking tokens or private save data.

## Contrato exato da v0.7.0

Publisher badges, catalog authority, external-content trust, Developer Mode restrictions and Native/L3 authorization boundaries.

- External RCC QML/JS is treated as untrusted application content.
- Official/Verified/Native trust comes only from authoritative YoungLion trust metadata, not manifest claims.
- Custom catalogs cannot mint YoungLion Official/Verified/Native-L3 badges.
- Developer-local RCCs are session-only and cannot escalate to Native/L3.
- Native loading is separately reviewed/hash-gated and disabled dynamically on Android/iOS.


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




## Compatibilidade e casos de falha

- A green/gold badge is a trust property, not a package preference.
- Separate QQmlEngine is not full hostile-code containment.
- Never persist raw developer credentials merely for convenience.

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

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

> Nomes de API, chaves de manifesto, formatos de arquivo e semântica de confiança são canônicos no código-fonte do repositório. Em caso de conflito, prevalece o contrato fonte.

## Páginas relacionadas

[Home](PT-Home) · [Getting Started](PT-Getting-Started) · [User Guide](PT-User-Guide) · [Architecture](PT-Architecture) · [Content System](PT-Content-System) · [Developer Guide](PT-Developer-Guide) · [Package & SDK](PT-Package-SDK) · [Host Services](PT-Host-Services) · [Plugin Levels](PT-Plugin-Levels) · [Theme & Localization](PT-Theme-Localization) · [Localization](PT-Localization) · [Save & Lifecycle](PT-Save-Lifecycle) · [Save System](PT-Save-System) · [Publisher Trust & Security](PT-Trust-Security) · [Security Model](PT-Security-Model) · [Build & Troubleshooting](PT-Build-Troubleshooting) · [Testing & QA](PT-Testing-QA) · [Licensing & Publishing](PT-Licensing-Publishing) · [FAQ](PT-FAQ) · [Version 0.7.0](PT-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Trust-Security) · [🌐](Languages)
