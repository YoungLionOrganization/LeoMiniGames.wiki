# Confiance et sécurité — LeoMiniGames v0.7.0

> **Français · LeoMiniGames v0.7.0 · runtime supported**

Cette page documente en détail Publisher Trust & Security pour LeoMiniGames v0.7.0. Elle combine les étapes pratiques pour utilisateurs, développeurs, éditeurs et mainteneurs avec les règles exactes d’exécution et de paquet.

**Cette langue est prise en charge par l’application v0.7.0.**

La règle centrale de v0.7.0 est de préserver le contenu hérité pris en charge tout en orientant le nouveau contenu vers des services hôte limités, la négociation de capacités et une validation explicite.

Avant qu’une modification soit considérée comme terminée, il faut vérifier le comportement runtime, les ressources, la localisation, la persistance, le cycle de vie, les entrées, l’audio et l’empaquetage desktop/mobile.

## Portée et objectif

> **Français · v0.7.0 core documentation**

Le contenu RCC externe est non fiable jusqu’à validation. Le host contrôle namespaces, capabilities et trust publisher, expose des services limités et conserve Native/L3 dans une voie séparée à forte confiance.

## Points contractuels v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Références techniques canoniques

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Pages principales associées

- [Architecture](FR-Architecture)
- [Paquets et SDK](FR-Package-SDK)
- [Build et dépannage](FR-Build-Troubleshooting)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flux de travail pratique

1. Validate package structure and SHA-256.
2. Resolve publisher trust only from the canonical trusted boundary.
3. Create scoped services and external engine.
4. Deny undeclared modern network access.
5. Record diagnostics without leaking tokens or private save data.

## Contrat exact v0.7.0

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




## Compatibilité et cas d’échec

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

## Liste de contrôle de publication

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

> Les noms d’API, clés de manifeste, formats de fichier et règles de confiance sont canoniques dans le code source du dépôt. En cas de conflit, le contrat source prévaut.

## Pages associées

[Home](FR-Home) · [Getting Started](FR-Getting-Started) · [User Guide](FR-User-Guide) · [Architecture](FR-Architecture) · [Content System](FR-Content-System) · [Developer Guide](FR-Developer-Guide) · [Package & SDK](FR-Package-SDK) · [Host Services](FR-Host-Services) · [Plugin Levels](FR-Plugin-Levels) · [Theme & Localization](FR-Theme-Localization) · [Localization](FR-Localization) · [Save & Lifecycle](FR-Save-Lifecycle) · [Save System](FR-Save-System) · [Publisher Trust & Security](FR-Trust-Security) · [Security Model](FR-Security-Model) · [Build & Troubleshooting](FR-Build-Troubleshooting) · [Testing & QA](FR-Testing-QA) · [Licensing & Publishing](FR-Licensing-Publishing) · [FAQ](FR-FAQ) · [Version 0.7.0](FR-Version-0.7.0)
